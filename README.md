# hOUR Chain (HBC)

hOUR Chain is the creator rights, provenance, access, and settlement protocol for the Witching Hour ecosystem.


## hOURs and real creative time

**Spending hOURS like currency: make the real hours behind creative work visible, attributable, and compensable.**

The hOUR Chain (HBC) product model connects hOURs to actual hours spent producing, engineering, rehearsing, performing, designing, and doing other creative work. Participants should be able to document their time, attach supporting evidence, mutually approve contributions, and connect approved records to agreed fees, rights splits, or revenue-sharing terms.

An approved hour is a contribution record. Its monetary value and any associated rights depend on the participants' agreement. The time record, rights agreement, payment obligation, and settlement receipt must remain distinct and traceable. This concept does not establish a token conversion rate or change the current token model.

This is a product and implementation requirement; the complete time-recording and approval workflow is not claimed as implemented. See [Real-hours contribution model](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/TIME-CONTRIBUTIONS.md) for the workflow, integration boundaries, and future GCUL adapter requirements.

## Status

Pre-alpha protocol definition. Chain direction (see [ADR-0005](docs/ADR-0005-cosmos-evm-l1.md), which supersedes [ADR-0004](docs/ADR-0004-solana-consent-base-payments.md)):

- **hOUR Chain L1:** a Cosmos SDK chain with EVM compatibility ([`cosmos/evm`](https://github.com/cosmos/evm) v0.7.0) and IBC, chosen on Chainlink's recommendation. **Devnet scaffold only** in [`chain/`](chain/); not audited, no public testnet or mainnet.
- **Filecoin:** durable evidence/archive layer in [`hour-chain-filecoin`](https://github.com/witchinghourartcollective/hour-chain-filecoin).
- **Bitcoin Lightning:** payment adapter. **Planned.**
- **GCUL (Google Cloud Universal Ledger):** settlement adapter. Accounts and a test transfer are verified on the no-value `integration-testing` network; the adapter is **not implemented**. See [GCUL-INTEGRATION-TESTING.md](docs/GCUL-INTEGRATION-TESTING.md).
- **Open decisions:** token model and validator model (ADR-0005). Chainlink CCIP does not support Cosmos/IBC chains, so the CCIP route (onboard HBC as an EVM chain, or go through Base) is also open.

[ADR-0008](docs/ADR-0008-solana-filecoin-ibc.md) restores Solana consent/attestations as an active major workstream alongside the Cosmos EVM L1, Filecoin evidence, and existing Base integrations. This lifts the development pause; it does not claim these components are deployed or IBC-connected. See the [live-readiness checklist](docs/LIVE-READINESS.md).

**Security direction:** hOUR Chain is post-quantum-native by design. Disclosure: the current Cosmos/CometBFT validator keys (Ed25519) and EVM account keys (secp256k1) are not post-quantum, so no end-to-end post-quantum claim is made (ADR-0005). Post-quantum authorization, algorithm agility, and protocol-level key rotation are genesis requirements, including for users, validators, governance, treasury, recovery, bridges, proofs, and upgrades. See [ADR-0002](docs/ADR-0002-post-quantum-native-cryptography.md).

## Existing ecosystem

- **Phigit OS:** local-first evidence, identity, verification, chain reads, and auditable reporting.
- **Witching Hour App:** primary web product and creator-facing protocol client.
- **Witching-hOUR-Live-App:** live production and performance-event client.
- **WHM onchain agent:** automated wallet, trading, payment, and x402 execution workflows.
- **hOUR Chain:** shared protocol, schemas, contracts, indexer, SDK, and verified read model.

## Initial protocol primitives

1. Wallet-rotatable creator identity and attestations.
2. Work, recording, release, and performance registry.
3. Versioned contributor and rights-split graph.
4. Signed append-only provenance events.
5. Deterministic settlement instructions and receipts.
6. Access credentials and memberships.
7. Scoped agent permissions, budgets, simulations, and approvals.
8. Live-session and performance events.

## Repository map

What exists today:

- `SPEC.md`, `TRUST-MODEL.md`, `THREAT-MODEL.md` — protocol specification and security model.
- `specs/` — canonical event-envelope schema, signature-suite registry, conformance check, and the first-release fixture template.
- `packages/pqc-profile/` — reference implementation of the PQC signing profile: canonical signing bytes, ML-DSA-65 and SLH-DSA-SHA2-128s sign/verify, fail-closed suite/version/key-type checks, and signed evidence chains with linked renewals and externally pinned heads. See [PQC evidence rollout](docs/PQC-EVIDENCE-ROLLOUT.md) for APIs, trust boundaries and downstream gates.
- `chain/` — Cosmos EVM node scaffold (`hourd`) and single-node devnet.
- `docs/` — architecture decisions, signature canonicalization, first-release pilot, funding, and cloud-cost baseline.
- `site/` — the mirrorizm.com landing page and its Shopify section.

Related repositories: [`hour-chain-solana`](https://github.com/witchinghourartcollective/hour-chain-solana) (active consent workstream per ADR-0008; pre-alpha); Filecoin evidence in [`hour-chain-filecoin`](https://github.com/witchinghourartcollective/hour-chain-filecoin).

Planned, not yet started: TypeScript SDK and Phigit Python adapter, indexer and verified read model, protocol explorer, and Phigit / Witching Hour App / Live App / agent / Lightning adapters.

## Quick start

Requires Node.js 24.7 or later (native ML-DSA and SLH-DSA in `node:crypto`) and Python 3.

```sh
npm ci
npm test                 # PQC signing-profile tests
npm run check:conformance  # SPEC.md and the envelope schema agree
```

## Decisions

- [ADR-0001](docs/ADR-0001-phase-1-settlement.md) — Base as the Phase 1 settlement network.
- [ADR-0002](docs/ADR-0002-post-quantum-native-cryptography.md) — post-quantum-native cryptography.
- [ADR-0004](docs/ADR-0004-solana-consent-base-payments.md) — Solana for consent and
  attestations, Base for payments (amends ADR-0001). **Superseded by ADR-0005.**
- [ADR-0005](docs/ADR-0005-cosmos-evm-l1.md) — hOUR Chain as a Cosmos SDK L1 with EVM
  compatibility (supersedes ADR-0004).
- [ADR-0003](docs/ADR-0003-event-envelope-boundary.md) — boundary between this
  envelope and the `witching-hour-platform` envelope, and where Lightning
  telemetry versus Lightning settlement each belong.

## Phase 0

- Define actors, trust boundaries, identifiers, and the canonical event envelope.
- Model one real release with contributors, rights, splits, and evidence.
- Establish post-quantum signature profiles, key rotation, agent permissions, approvals, and settlement receipts.
- Benchmark PQC transaction size, verification cost, mobile-wallet behavior, and infrastructure impact.
- Create a cloud-cost baseline and funding application package. See `docs/CLOUD-COST-BASELINE.md`.

## Safety and compliance

- Never commit secrets, private keys, wallet material, or production credentials.
- Default fund-moving automation to simulation and explicit approval.
- Keep user funds non-custodial where practical.
- Treat administrator, exchanger, money-transmission, securities, sanctions, and music-rights questions as implementation-dependent legal work.
- No token sale or public mainnet claim is authorized by this repository.

## Planning

- [Notion strategy and 12-month plan](https://app.notion.com/p/3d146bde34d981ae9b91ca850b6efcb9)
- [Proposed architecture in FigJam](https://www.figma.com/board/VMjj9CL9QY5rIaiFyKNggg?architecture=true)
- [GCUL USD issuer business plan draft](docs/GCUL-USD-ISSUER-BUSINESS-PLAN.md)
- [GCUL USD technical design and readiness](docs/GCUL-USD-TECHNICAL-READINESS.md)
- [GENIUS Act / PPSI control readiness matrix](docs/GENIUS-PPSI-READINESS-MATRIX.md)
- [GCUL USD readiness gate workbook](docs/GCUL-USD-GATE-WORKBOOK.md)
- [Witching Hour Music counsel intake brief](docs/GCUL-USD-COUNSEL-INTAKE.md)

## License

Proprietary until an explicit licensing decision is recorded.

## Devnet quickstart

Requires Go 1.25.9+ and `jq`.

```sh
cd chain
go build -o build/hourd ./cmd/evmd
PATH=$PWD/build:$PATH ./devnet.sh --no-install -y
```

Chain-id `hour_9000-1`, EVM chain id 9000, denom `ahbc`; EVM JSON-RPC on `localhost:8545`, CometBFT RPC on `localhost:26657`.

## SocialFi creator community

SocialFi is a first-class product surface for profiles, public updates, collaboration, real creative hours and support intents. See [SocialFi contract and integration boundaries](docs/SOCIALFI.md) and `packages/socialfi/src/index.mjs`. Social activity is distinct from signed rights consent, token rewards and settlement.
