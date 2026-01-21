<h1 data-pm-slice="1 3 []">Technical Specification: Stellar Treasury-Linked Issuance Platform (TLIP) v1.0</h1>
Metadata | Details
-- | --
Author | Senior Solution Architect
Based On | PRD v1.1, Solvency Oracle API v1.1
Target Stack | Node.js (TypeScript), PostgreSQL, Docker
Goal | Speed to POC, Extensibility for SEP-24

<h2>1. System Architecture</h2><p>TLIP is a monolithic Node.js application packaged as a Docker container. It exposes a REST API for Partners/Ops and runs background workers for blockchain monitoring.</p><h3>1.1 High-Level Diagram</h3><pre><code>graph TD
    subgraph "External World"
        Partner[Partner System]
        Bank[Bank Webhook]
        Stellar[Stellar Network]
    end

    subgraph "TLIP Appliance (Docker)"
        API[API Service (Fastify)]
        Worker[Background Worker]
        DB[(PostgreSQL)]
    end

    Partner --&gt;|REST /mint| API
    Bank --&gt;|Webhook| API
    API --&gt;|Read/Write| DB
    
    Worker --&gt;|Watch Vault| Stellar
    Worker --&gt;|Submit Tx| Stellar
    Worker --&gt;|Poll Prices| Oracle_Source
    Worker --&gt;|Read Job| DB
</code></pre><h3>1.2 Technology Stack Selection</h3><ul><li><p><strong>Runtime:</strong> Node.js v20+ (LTS).</p></li><li><p><strong>Language:</strong> TypeScript 5.x (Strict Mode).</p></li><li><p><strong>Web Framework:</strong> <strong>Fastify</strong> (High perf, schema-based validation).</p></li><li><p><strong>Database:</strong> <strong>PostgreSQL 16</strong>.</p></li><li><p><strong>ORM:</strong> <strong>Prisma</strong> (Fastest generic implementation, type-safety).</p></li><li><p><strong>Queues:</strong> <strong>BullMQ</strong> (Redis-backed) for reliable transaction submission.</p></li><li><p><strong>Stellar SDK:</strong> <code>@stellar/stellar-sdk</code> (Official JS SDK).</p></li></ul><h2>2. Database Schema (Prisma Spec)</h2><p>This schema captures the core entities: Partners, Assets, and the Ledger.</p><pre><code>// schema.prisma

model Partner {
  id              String   @id @default(uuid())
  legalName       String
  kybStatus       String   // PENDING, APPROVED, REJECTED
  apiKey          String   @unique // Hashed
  whitelistedIban String[]
  whitelistedKeys String[] // Stellar Public Keys
  transactions    Transaction[]
  createdAt       DateTime @default(now())
}

model AssetConfig {
  code            String   @id // e.g., "USDY"
  issuer          String
  type            String   // RWA, FIAT
  oracleSource    String   // CHAINLINK, API
  oracleUrl       String?
  lastPrice       Decimal  @default(1.0)
  lastPriceUpdate DateTime @default(now())
  maxNavAgeHours  Int      @default(72)
}

model Transaction {
  id              String   @id @default(uuid())
  partnerId       String
  type            String   // MINT_SWAP, MINT_FIAT, REDEEM
  status          String   // PENDING_BANK, PENDING_BLOCKCHAIN, CONFIRMED, FAILED
  amount          Decimal
  assetCode       String
  txHash          String?  // Stellar Transaction Hash
  bankRef         String?  // Wire Reference Code
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  partner         Partner  @relation(fields: [partnerId], references: [id])
}

model SolvencySnapshot {
  id              Int      @id @default(autoincrement())
  timestamp       DateTime @default(now())
  fiatTotal       Decimal
  rwaTotalVal     Decimal
  supplyTotal     Decimal
  isSolvent       Boolean
}
</code></pre><h2>3. Core Modules &amp; Implementation Logic</h2><h3>3.1 Module: Solvency Oracle (The Brain)</h3><p><strong>Responsibility:</strong> Aggregates data to answer "Can we mint?"
<strong>Implementation:</strong></p><ul><li><p><strong>Input:</strong> <code>AssetConfig</code> table, Bank Webhook Data (sum of settled fiat).</p></li><li><p><strong>Logic:</strong></p><ol><li><p>Fetch latest RWA Balance from the <strong>Vault Account</strong> on Stellar (using <code>server.loadAccount</code>).</p></li><li><p>Fetch latest RWA Price from <code>oracleUrl</code>.</p></li><li><p>Check Staleness: <code>if (now - lastPriceUpdate &gt; maxNavAgeHours) throw StalePriceError</code>.</p></li><li><p>Calculate: <code>Capacity = (Fiat_Settled + (RWA_Units * Price)) - Current_Supply</code>.</p></li></ol></li><li><p><strong>Reuse:</strong> Use <code>stellar-sdk</code> to query the Vault Account balances.</p></li></ul><h3>3.2 Module: Stellar Watcher (Ingress)</h3><p><strong>Responsibility:</strong> Detect "Swap" deposits (Partner sends RWA to Issuer).
<strong>Implementation:</strong></p><ul><li><p><strong>Tools:</strong> <code>@stellar/stellar-sdk</code> <code>Server.payments().stream()</code>.</p></li><li><p><strong>Flow:</strong></p><ol><li><p>Open Stream on <code>TLIP_VAULT_PUBLIC_KEY</code>.</p></li><li><p>On <code>payment</code> event:</p><ul><li><p>Verify Sender is in <code>Partner.whitelistedKeys</code>.</p></li><li><p>Verify Asset is in <code>AssetConfig</code> (e.g., USDY).</p></li><li><p><strong>Action:</strong> Create <code>Transaction</code> record: <code>type: MINT_SWAP</code>, <code>status: PENDING_BLOCKCHAIN</code>, <code>amount: payment.amount</code>.</p></li><li><p><strong>Action:</strong> Add Job to <code>MintQueue</code>.</p></li></ul></li></ol></li></ul><h3>3.3 Module: Minting Guard (Egress)</h3><p><strong>Responsibility:</strong> Process the <code>MintQueue</code> and sign transactions.
<strong>Implementation:</strong></p><ul><li><p><strong>Trigger:</strong> BullMQ Job Processor.</p></li><li><p><strong>Flow:</strong></p><ol><li><p><strong>Lock:</strong> Database transaction start.</p></li><li><p><strong>Solvency Check:</strong> Call <code>SolvencyModule.check(job.amount)</code>. If fails, mark Job FAILED.</p></li><li><p><strong>Build Tx:</strong></p><pre><code>const tx = new TransactionBuilder(sourceAccount, { fee: BASE_FEE })
  .addOperation(Operation.payment({
    destination: job.partnerAddress,
    asset: STABLECOIN_ASSET,
    amount: job.amount
  }))
  .build();
</code></pre></li><li><p><strong>Sign:</strong> Sign with <code>DISTRIBUTION_SECRET_KEY</code> (loaded from ENV or KMS).</p></li><li><p><strong>Submit:</strong> <code>server.submitTransaction(tx)</code>.</p></li><li><p><strong>Update DB:</strong> Mark <code>Transaction</code> as <code>CONFIRMED</code>.</p></li></ol></li></ul><h2>4. API Specification (Implementation Notes)</h2><p>Follow the <code>Solvency_Oracle_API.yaml</code> exactly.
<strong>Authentication:</strong></p><ul><li><p>Implement a Fastify Middleware <code>verifyApiKey</code>.</p></li><li><p>Look up <code>Partner</code> by <code>apiKey</code>.</p></li><li><p>Attach <code>partner</code> object to the Request context.</p></li></ul><h2>5. Security &amp; Deployment</h2><h3>5.1 Key Management (Critical)</h3><ul><li><p><strong>Development:</strong> Load keys from <code>.env</code> file.</p></li><li><p><strong>Production:</strong> The <code>Tech Lead</code> must enforce using a Secret Manager (AWS Secrets Manager / HashiCorp Vault). The application should accept keys injected at runtime, NOT stored on disk.</p></li><li><p><strong>Distribution Account Setup:</strong></p><ul><li><p>The Distribution Account must have:</p><ul><li><p><code>Master Weight: 0</code> (Optional, if multisig used).</p></li><li><p><code>Medium Threshold: 2</code> (Example).</p></li></ul></li><li><p><strong>TLIP Role:</strong> TLIP holds <em>one</em> key. For high-value mints, we might eventually require a 2nd signature (out of scope for v1, but keep architecture open).</p></li></ul></li></ul><h3>5.2 Deployment (Docker Compose)</h3><p>We deliver a <code>docker-compose.yml</code> for the "Appliance" feel.</p><pre><code>version: '3.8'
services:
  tlip-core:
    build: .
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/tlip
      - STELLAR_NETWORK=TESTNET
      - DISTRIBUTION_SECRET=S...
    depends_on:
      - db
      - redis
    ports:
      - "8080:8080"

  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:alpine
</code></pre><h2>6. Testing Strategy</h2><ol><li><p><strong>Unit Tests (Jest):</strong></p><ul><li><p>Test <code>SolvencyModule</code> math. "If RWA price drops 50%, does mint fail?" -&gt; <strong>Required.</strong></p></li></ul></li><li><p><strong>Integration Tests (Testnet):</strong></p><ul><li><p><strong>Script:</strong> <code>scripts/simulate_partner_flow.ts</code></p></li><li><ol><li><p>Create random Keypair (Partner).</p></li></ol></li><li><ol start="2"><li><p>Whitelist Keypair via Admin API.</p></li></ol></li><li><ol start="3"><li><p>Partner sends 10 XLM (simulating RWA) to Vault.</p></li></ol></li><li><ol start="4"><li><p>Wait 10s.</p></li></ol></li><li><ol start="5"><li><p>Verify Partner received 10 Stablecoin.</p></li></ol></li></ul></li></ol><h2>7. Development Roadmap (Speed Protocol)</h2><ul><li><p><strong>Day 1:</strong> Init Repo, Prisma Schema, Docker setup.</p></li><li><p><strong>Day 2:</strong> Build <code>SolvencyModule</code> &amp; Bank Webhook Mock.</p></li><li><p><strong>Day 3:</strong> Build <code>StellarWatcher</code> (Ingress).</p></li><li><p><strong>Day 4:</strong> Build <code>MintingGuard</code> (Egress).</p></li><li><p><strong>Day 5:</strong> End-to-End Test on Testnet.</p></li></ul><h2>8. Reference Links &amp; Tools</h2><ul><li><p><strong>Stellar SDK:</strong> https://developers.stellar.org/docs/tools/sdks/library</p></li><li><p><strong>Anchor Platform (Future):</strong> https://developers.stellar.org/docs/platforms/anchor-platform</p></li><li><p><strong>Fastify:</strong> https://www.fastify.io/</p></li><li><p><strong>BullMQ:</strong> https://docs.bullmq.io/</p></li></ul>
