# research-docs
StearnFinance Research Docs

## StearnFinance — Institutional Grade Architecture

Here's the honest diagnosis first. What makes something **truly institutional grade** isn't just adding a KYC checkbox. Institutions need four things simultaneously:

1. **Identity gating** — only verified counterparties can hold/trade positions
2. **Auditability** — every yield flow traceable for reporting/accounting
3. **Regulatory controls** — clawback, freeze, transfer restrictions baked in
4. **Private settlement** — trade without revealing position size to the market

Stellar actually has all four primitives natively. The question is how you **compose** them into StearnFinance. Here's the full redesigned architecture:

---

### StearnFinance — Institutional Yield Separation Protocol on Stellar

#### The Core Mechanic (unchanged)
Deposit RWA → split into **Principal Token (PT)** + **Yield Token (YT)** → trade them independently via SushiSwap V3 pools.

#### The Institutional Layer — 4 additions:

**1. On-chain Identity via Stellar Authorization Flags + SEP-0012**

Stellar has native asset controls including authorization flags, clawback, and transaction-level approvals to help issuers meet regulatory requirements, plus standardized AML/KYC data sharing and compliance workflows built into the protocol. This means your PT and YT tokens are **not freely transferable by default**. Every holder must be authorized. You integrate SEP-0012 (KYC anchor standard) so that:
- Wallets go through a one-time KYC flow via an existing anchor (e.g. FinClusive — already on Stellar)
- Authorization flag is set on their account
- PT/YT transfers are gated — unverified wallets literally can't receive them at the protocol level
- This isn't bolted-on compliance. It's enforced at the asset layer.

**2. Travel Rule Compliance via FinClusive CaaS**

FinClusive's Compliance-as-a-Service creates a shared KYC utility across anchors — five different originators can do near-instant cross-verification of clients without repeating the process, with full Travel Rule compliance and an audit trail traceable for AML purposes. You plug into this. When an institution buys YT from another institution, the Travel Rule metadata travels with the transaction automatically. This is the difference between "we checked KYC at onboarding" and "every transaction is regulatorily sound" — which is what matters for MiCA and the GENIUS Act.

**3. Clawback + Freeze Controls for Regulatory Events**

If a sanctioned wallet somehow gets through (or a court order arrives), compliance logic can be written directly into Soroban smart contracts enabling automated restrictions, monitoring and reporting. Your PT/YT contracts have a designated compliance admin key (could be a multisig of the protocol + a licensed compliance provider) that can freeze or clawback tokens. This is what Franklin Templeton and WisdomTree require before holding anything — it mirrors how traditional fund administration works.

**4. ZK Private Settlement for Whale Positions**

Stellar has introduced privacy tools designed for compliance protocols, allowing private institutional transactions while maintaining regulatory oversight. When a $10M institution sells their YT position, that trade should not be visible on-chain before it settles — it would move the market. You use Stellar's ZK private payments layer for large trades above a configurable threshold (e.g. $500K+), while smaller retail trades remain public. Institutions get dark-pool-style privacy; regulators still get the audit trail via the ZK proof. This is the killer feature no competitor has.

---

### The Full Picture

```
┌─────────────────────────────────────────────────────┐
│                   StearnFinance                         │
├─────────────────────────────────────────────────────┤
│  RWA Deposit Layer                                  │
│  Ondo USDY / Franklin Templeton FOBXX / WisdomTree  │
│  → Soroban Vault Contract                           │
├─────────────────────────────────────────────────────┤
│  Token Split Layer                                  │
│  PT (Principal Token) + YT (Yield Token)            │
│  Both issued with Authorization Flags ON            │
├─────────────────────────────────────────────────────┤
│  Compliance Layer                                   │
│  SEP-0012 KYC anchor → FinClusive CaaS              │
│  Travel Rule metadata on every transfer             │
│  Clawback/Freeze admin multisig                     │
│  Elliptic AML screening (SDF partner, already live) │
├─────────────────────────────────────────────────────┤
│  Trading Layer                                      │
│  SushiSwap V3 pools for PT/YT                       │
│  ZK private settlement for trades > $500K           │
│  Axelar bridge for cross-chain YT demand            │
├─────────────────────────────────────────────────────┤
│  Reporting Layer                                    │
│  On-chain audit trail for every yield distribution  │
│  MiCA-compatible reporting export                   │
│  Institutional dashboard (positions, yield, tax)    │
└─────────────────────────────────────────────────────┘
```

---
