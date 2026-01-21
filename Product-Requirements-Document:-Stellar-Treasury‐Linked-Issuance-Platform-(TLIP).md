# **Product Requirements Document: Stellar Treasury-Linked Issuance Platform (TLIP)**

| Metadata | Details |
| Product Name | TLIP (Treasury-Linked Issuance Platform) |
| Version | 1.1 (Updated) |
| Status | APPROVED FOR POC |
| Target Persona | Local Fintech / Stablecoin Issuer (Ops-Heavy, Dev-Light) |
| Deployment Model | Self-Hosted Middleware "Appliance" (Docker/Helm) |

## **1. Executive Summary**

TLIP is a "compliance-in-a-box" middleware engine that enables Fintechs to issue retail-friendly stablecoins on Stellar. Unlike generic token minters, TLIP solves the Asset-Liability Management (ALM) problem by enforcing a strict 1:1 solvency check against a hybrid reserve of Off-Chain Fiat (Bank APIs) and On-Chain RWAs (e.g., Ondo USDY, Franklin FOBXX).

The Core Promise: "You cannot mint what you do not have." The system programmatically prevents insolvency events caused by operational error.

## **2. User Personas & Flows**

Primary Persona: The Operations Manager ("Ops")

* Profile: Non-technical. Manages daily liquidity rebalancing. Terrified of "breaking the peg."

* Goal: Approve KYB partners, monitor reserve levels, and generate audit reports for regulators.

* Key Friction: Currently manages reserves in Excel and mints tokens via CLI scripts (high risk).

Secondary Persona: The Wholesale Partner (Market Maker / Anchor)

* Profile: Institutional counterparty. Moves large volume (M+) in single transactions.

* Goal: Programmatically mint/redeem via API without manual emails. Needs visibility into "Pending" wires.

* Key Friction: "I sent the wire 4 hours ago, why don't I have my tokens yet?"

## **3. Functional Pillars**

**Pillar A: The "Stellar Appliance" (The Shield)**

Managed Middleware: The software runs as a self-contained Docker container in the issuer's cloud. It manages the Distribution_Account keys internally (Key Management Service integration required).

Asset Configuration (Hardcoded Best Practices):
* clawback_enabled: YES (Regulatory requirement).
* revocable: YES (Legacy support).
* auth_required: NO (Retail friction removal).
* Logic: Retail users can hold/transfer freely. Only "Direct Minters" (Anchors) need whitelist approval.

**Pillar B: The Solvency Engine (The Brain)**
* Hybrid Reserve Tracking: Aggregates two data sources into a single max_issuable_amount.
* Fiat Leg: Ingests webhooks from Banking Providers (e.g., Plaid, Yapily) to track unsettled and settled cash.
* RWA Leg: Monitors specific On-Chain Wallet Addresses for RWA holdings (e.g., "How many units of token USDY does the treasury hold?").
* The Valuation Normalizer: Converts RWA units -> USD Value using a trusted Oracle feed or API.
* Blocking Logic: If (Requested_Mint + Current_Supply) > (Fiat_Value + RWA_Value), the API returns 400 Insufficient Reserves.

**Pillar C: Distribution Rails (The Growth)**

Dual-Rail Minting:
* Swap-based Mint (On-Chain): Whitelisted partner sends 00k of USDY RWA -> TLIP Vault -> TLIP mints 00k Stablecoin -> Partner.
* Fiat-based Mint (Off-Chain): Partner wires 00k Fiat -> Bank Webhook hits TLIP -> TLIP mints 00k Stablecoin -> Partner.
* Pillar D: Partner Management (The Access Control)

The "Partner" Entity: A dedicated data structure for Institutional Counterparties (KYB cleared).
* Scoped API Keys: Partners generate API keys that only allow Mint/Redeem requests for their specific linked addresses.
* Address Whitelisting:
* Bank Accounts: One or more approved IBANs/Wire Instructions per partner. (Prevents 3rd party wire fraud).
* Wallet Addresses: One or more approved Stellar Public Keys per partner. (Prevents minting to unauthorized wallets).

Pending Balance Ledger:
* Problem: Wires take 24h+ to settle.
* Feature: Partners can query GET /balance to see available_balance (0) and pending_inbound (00k). This provides UI feedback that "We see your money, we are just waiting for the bank."

4. Technical Architecture

Component Diagram

[Partner System]      [Issuer Ops UI]
       |                     |
   (Partner API)       (Admin API)
       |                     |
       v                     v
    [TLIP MIDDLEWARE (Partner & Account Manager)]
           |                 |
           v                 v
   [Solvency Oracle]    [Stellar Network]



Critical "Do Not Build" List (Scope Cuts)

1. No Native DEX Bot: We will NOT build a market-making bot to defend the peg on the DEX. This is the responsibility of external Market Makers.
1. No Retail KYC: TLIP does not store PII for retail users. It relies on the Issuer's existing KYC system (Passthrough).
1. No Multi-Tenant SaaS: This is single-tenant software. We do not hold their keys.

5. Risks & Mitigation

| Risk | Impact | Mitigation Strategy |
| Stale RWA Pricing | RWA value drops on a weekend, but system mints at Friday's high price. | Staleness Guard: If RWA price feed is > MAX_NAV_AGE (e.g., 72h), Minting is paused automatically. |
| Bank API Latency | User wires funds, but Bank API is slow to update "Settled" balance. | Pending State: Partner sees "Pending" balance via API. Ops can manually "Override/Confirm" if they see funds in portal. |
| Key Loss | Issuer loses the Distribution key. | Multi-Sig Enforced: The "Appliance" setup script requires a 3-of-5 multisig setup on the distribution account before activation. |

6. Implementation Roadmap

Phase 1 (Month 1): Build the Solvency Oracle & Partner Ledger. (See Solvency_Oracle_API.yaml). Prove we can track reserves and attribute them to specific partners.

Phase 2 (Month 2): Build the Minting Guard. Connect the Oracle to the Stellar SDK to sign/block transactions.

Phase 3 (Month 3): SEP-24 / Anchor Integration. Add the standard Stellar interfaces for wallet interoperability.