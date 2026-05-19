# Programmable Asset Infrastructure Roadmap

This document translates the repo vision into an execution plan centered on two complementary layers:

- `token-lists`: identity, discovery, verification, trust, and indexing.
- `token-2022`: programmable asset behavior, templates, and developer tooling.

## North Star

Build a **programmable economic operating system for Solana** where:

- Identity is standardized and queryable.
- Token behavior is modular and composable.
- Governance and liquidity modules are plug-and-play.
- Developers can launch advanced assets without low-level SPL expertise.

## System Architecture

1. **Frontend Layer**
   - Dashboard, explorer, and API docs.
2. **Registry Layer (`token-lists`)**
   - Canonical metadata + verification + risk signals.
3. **Token-2022 Core (`token-2022`)**
   - Extensions abstraction and policy engine.
4. **Economic Modules**
   - Staking, treasury, governance, rewards, identity.
5. **Network Effect Layer**
   - DAOs, creators, apps, and marketplaces.

## Phase Plan

## Phase 1 (0-8 weeks): Foundation

### `token-lists` upgrades

Add modules:

- `/api`
- `/schema`
- `/verification`
- `/categories`
- `/security`
- `/extensions`
- `/logos`

Deliverables:

- Universal registry API (query by mint/symbol/tag/extension).
- Verification workflow (creator proofs + social attestations).
- Extension detection from on-chain account state.
- Risk scoring pipeline (heuristics + allow/deny lists).
- CDN-backed logo delivery and cache policy.

Suggested canonical schema:

```json
{
  "mint": "",
  "symbol": "",
  "name": "",
  "decimals": 0,
  "extensions": [],
  "verified": true,
  "risk_score": 0,
  "creator": "",
  "socials": {},
  "governance": {},
  "updated_at": ""
}
```

### `token-2022` upgrades

Add modules:

- `/extensions`
- `/hooks`
- `/templates`
- `/sdk/js`
- `/sdk/rust`
- `/cli`
- `/examples`
- `/tests`

Deliverables:

- Extension abstraction layer for transfer fees, hooks, metadata pointers, confidential transfers, and non-transferable behavior.
- Template system:
  - Creator token (royalty + metadata)
  - DAO token (governance + treasury)
  - Reputation token (soulbound)
  - Yield asset (interest-bearing)
  - Deflationary token (burn fee)
  - Compliance token (freeze/delegate)
- SDK and CLI to instantiate templates.

## Phase 2 (8-16 weeks): Token Studio

Build a first-party app that combines both repos.

Core features:

- Visual mint wizard (extensions by toggle).
- Behavior simulator (fees, hooks, transfer constraints).
- One-click registry sync and verification submission.
- Starter governance and treasury wiring.
- Audit output showing activated extensions and risk flags.

## Phase 3 (16-28 weeks): Ecosystem Flywheel

Open protocol surfaces:

- Extension marketplace (third-party hooks/modules).
- Revenue model (module fees, hosted verification tiers, enterprise SLAs).
- Partner integration kits for wallets/explorers/DAOs.
- Indexing APIs for analytics platforms.

## Product Positioning

Avoid:

- Meme-coin framing
- Pump-and-dump UX
- “Launch token fast” branding

Adopt:

- **Programmable Asset Infrastructure**
- **Economic Middleware for Solana**
- **Composable Token Intelligence Layer**

## Recommended Stack

- Backend: Rust, Node.js/TypeScript, PostgreSQL, Redis.
- Chain stack: Solana, Anchor, SPL Token-2022, Metaplex.
- RPC/MEV infra: Helius/Jito.
- Frontend: Next.js, Tailwind, shadcn/ui.
- Infra: Vercel, Cloudflare R2, Supabase, Railway/Fly.io.

## KPI Framework

Track these from day one:

- Number of verified assets in registry.
- Percentage of assets with detected Token-2022 extensions.
- Template deployments per week.
- API MAU (developers/apps).
- Time-to-launch for a programmable token.
- Security incidents prevented via risk scoring.

## Execution Priorities (Immediate)

1. Finalize registry schema v1 and migration path.
2. Ship `token-lists` read API + extension indexing.
3. Ship `token-2022` template engine + CLI alpha.
4. Launch Token Studio MVP with 3 templates.
5. Onboard 3-5 pilot teams (creator DAO, game studio, protocol treasury).

## Core Insight

Legacy SPL model:

- `token = balance`

Token-2022 model:

- `token = programmable behavior`

That shift is the strategic moat. Treat your platform as the default control plane for programmable asset design, verification, and lifecycle management.
