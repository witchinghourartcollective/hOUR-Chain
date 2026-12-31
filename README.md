# hOUR Chain

hOUR Chain is a creator-rights, provenance, approvals, and settlement protocol for music and creative work. It is built by Witching Hour Music (Fletcher Vaughn). The source is public; the license remains proprietary until an explicit licensing decision is recorded. The protocol records who made a work, what evidence supports that claim, how rights and splits change, which actions were authorized, and how a settlement can be verified. An approved hour of creative work is a contribution record; its monetary value depends on the participants' agreement, and this repository defines no token conversion rate.

This repository holds the protocol specification, JSON schemas, a post-quantum signing profile, a real-hours contribution workflow, a GCUL settlement adapter, SocialFi draft validation, a Cosmos EVM node scaffold, and paste-ready pages for [mirrorizm.com](https://mirrorizm.com). Related consent and archive work lives in sibling repositories listed below.

## Status

**Pre-alpha.** There is no public testnet, no mainnet, no token sale, and no independent security audit. Nothing in this repository authorizes live-value settlement.

What works today, as exercised by the tests in this repository:

- **Protocol docs and schemas.** [`SPEC.md`](SPEC.md), [`TRUST-MODEL.md`](TRUST-MODEL.md), [`THREAT-MODEL.md`](THREAT-MODEL.md), the event-envelope schema, payload schemas, and a conformance check that `SPEC.md` and the envelope schema still agree.
- **Post-quantum signing profile** ([`packages/pqc-profile/`](packages/pqc-profile/)). Canonical signing bytes; ML-DSA-65 and SLH-DSA-SHA2-128s sign/verify; fail-closed suite, version, and key-type checks; signed evidence chains with linked renewals and externally pinned heads. See [PQC evidence rollout](docs/PQC-EVIDENCE-ROLLOUT.md).
- **Real-hours contributions** ([`packages/time-contributions/`](packages/time-contributions/)). Claim, review, agreement, obligation, AI disclosure, durable SQLite storage, and the `hour-time` CLI. Tested offline, including an end-to-end path through the GCUL adapter on a fake ledger. An application UI and a pilot with independent collaborators are not built. See [TIME-CONTRIBUTIONS.md](docs/TIME-CONTRIBUTIONS.md).
- **GCUL settlement adapter** ([`packages/gcul-adapter/`](packages/gcul-adapter/), [`contracts/gcul/`](contracts/gcul/)). Pays approved settlement instructions through contract v2, at most once per leg, and reconciles results. Tested offline against `FakeLedger`. A simulated-record pilot ran on Google Cloud Universal Ledger `integration-testing` (no real value) on 2026-11-24; evidence is in [`docs/evidence/gcul-pilot-20261124/`](docs/evidence/gcul-pilot-20261124/). Real-value settlement is not implemented. See [ADR-0009](docs/ADR-0009-gcul-settlement-adapter.md) and [GCUL-INTEGRATION-TESTING.md](docs/GCUL-INTEGRATION-TESTING.md).
- **SocialFi draft boundary** ([`packages/socialfi/`](packages/socialfi/)). Validates unsigned off-chain SocialFi drafts. A draft is not consent, on-chain state, a reward, or a settlement receipt. See [SOCIALFI.md](docs/SOCIALFI.md).
- **Cosmos EVM node scaffold** ([`chain/`](chain/)). Single-node `hourd` devnet based on `cosmos/evm` v0.7.0. Not audited. Known development mnemonics; do not expose it to the Internet.

Chain direction ([ADR-0005](docs/ADR-0005-cosmos-evm-l1.md), amended by [ADR-0008](docs/ADR-0008-solana-filecoin-ibc.md)):

- **hOUR Chain L1:** Cosmos SDK with EVM compatibility and IBC. Devnet scaffold only.
- **Solana:** consent and attestations, in [`hour-chain-solana`](https://github.com/witchinghourartcollective/hour-chain-solana) (pre-alpha; not deployed from this repository).
- **Filecoin:** durable evidence/archive, in [`hour-chain-filecoin`](https://github.com/witchinghourartcollective/hour-chain-filecoin).
- **Base:** existing hOUR token and external settlement/bridge integrations, retained by ADR-0008.
- **Bitcoin Lightning:** payment adapter. Planned.
- **GCUL:** external settlement adapter, as above.
- **Open decisions:** token model and validator model (ADR-0005). Chainlink CCIP does not support Cosmos/IBC chains.

**Security direction:** post-quantum-native by design ([ADR-0002](docs/ADR-0002-post-quantum-native-cryptography.md)). The current Cosmos/CometBFT validator keys (Ed25519) and EVM account keys (secp256k1) are not post-quantum, so this repository makes no end-to-end post-quantum claim.

## What is in this repository

| Path | Role |
| --- | --- |
| [`SPEC.md`](SPEC.md), [`TRUST-MODEL.md`](TRUST-MODEL.md), [`THREAT-MODEL.md`](THREAT-MODEL.md) | Protocol specification and security model |
| [`specs/`](specs/) | Event envelope, signature-suite registry, payload schemas, fixtures, conformance check |
| [`packages/pqc-profile/`](packages/pqc-profile/) | PQC signing and evidence-chain reference |
| [`packages/time-contributions/`](packages/time-contributions/) | Real-hours workflow, durable store, `hour-time` CLI |
| [`packages/gcul-adapter/`](packages/gcul-adapter/) | GCUL settlement adapter and settle/pilot scripts |
| [`packages/socialfi/`](packages/socialfi/) | SocialFi draft validator |
| [`contracts/gcul/`](contracts/gcul/) | GCUL receipt (v1) and atomic settlement (v2) contracts |
| [`chain/`](chain/) | Cosmos EVM node scaffold and single-node devnet |
| [`docs/`](docs/) | ADRs, pilots, funding notes, GCUL evidence |
| [`site/`](site/) | mirrorizm.com landing page and Shopify section |
| [`scripts/`](scripts/) | Read-only runtime checks and GCUL Cloud Shell setup |

Related repositories:

- [`hour-chain-solana`](https://github.com/witchinghourartcollective/hour-chain-solana) — Solana consent kit (pre-alpha)
- [`hour-chain-filecoin`](https://github.com/witchinghourartcollective/hour-chain-filecoin) — Filecoin evidence and archive

Still planned, not started here: TypeScript SDK, Phigit Python adapter, indexer and verified read model, protocol explorer, and Phigit / Witching Hour App / Live App / agent / Lightning adapters.

## Install, build, and test

Protocol packages need Node.js 24.7 or later (native ML-DSA and SLH-DSA in `node:crypto`) and Python 3. The node scaffold needs Go 1.26.0 or later (see [`chain/go.mod`](chain/go.mod)) and `jq` for the devnet script.

```sh
npm ci
npm test                      # Node tests for packages, schemas, and runtime checks
npm run check:conformance     # SPEC.md and the envelope schema agree
npm run test:contracts        # GCUL contract tests (stub ledger; no network)
npm run check                 # test + conformance + contract tests
```

Build and test the node scaffold:

```sh
cd chain
go build -o build/hourd ./cmd/evmd
go test ./...
```

Single-node devnet (local only):

```sh
cd chain
go build -o build/hourd ./cmd/evmd
PATH=$PWD/build:$PATH ./devnet.sh --no-install -y
```

Chain-id `hour_9000-1`, EVM chain id 9000, denom `ahbc`; EVM JSON-RPC on `localhost:8545`, CometBFT RPC on `localhost:26657`. See [`chain/README.md`](chain/README.md).

Real-hours CLI:

```sh
npm run hour-time -- help
```

CI on every push and pull request runs the Node tests, the conformance check, the GCUL contract tests, a `gofmt` check, the chain build, and chain tests.

## Decisions

- [ADR-0001](docs/ADR-0001-phase-1-settlement.md) — Base as the Phase 1 settlement network.
- [ADR-0002](docs/ADR-0002-post-quantum-native-cryptography.md) — post-quantum-native cryptography.
- [ADR-0003](docs/ADR-0003-event-envelope-boundary.md) — boundary between this envelope and the `witching-hour-platform` envelope.
- [ADR-0004](docs/ADR-0004-solana-consent-base-payments.md) — Solana for consent and attestations, Base for payments. **Superseded by ADR-0005.**
- [ADR-0005](docs/ADR-0005-cosmos-evm-l1.md) — hOUR Chain as a Cosmos SDK L1 with EVM compatibility.
- [ADR-0008](docs/ADR-0008-solana-filecoin-ibc.md) — Solana consent restored alongside the Cosmos EVM L1, Filecoin evidence, and Base integrations. ADR-0006 and ADR-0007 are reserved.
- [ADR-0009](docs/ADR-0009-gcul-settlement-adapter.md) — GCUL settlement adapter (proposed; adapter implemented and tested as described above).

## Safety and compliance

- Never commit secrets, private keys, wallet material, or production credentials.
- Default fund-moving automation to simulation and explicit approval.
- Keep user funds non-custodial where practical.
- Treat administrator, exchanger, money-transmission, securities, sanctions, and music-rights questions as implementation-dependent legal work.
- No token sale or public mainnet claim is authorized by this repository.
- Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## Funding and planning notes

These documents are owner-reported planning material, not audited financials:

- [FUNDING.md](docs/FUNDING.md)
- [CLOUD-COST-BASELINE.md](docs/CLOUD-COST-BASELINE.md)
- [GOOGLE-WEB3-CREDITS.md](docs/GOOGLE-WEB3-CREDITS.md)
- [LIVE-READINESS.md](docs/LIVE-READINESS.md)
- [GENIUS Act / PPSI control readiness matrix](docs/GENIUS-PPSI-READINESS-MATRIX.md)
- [Notion strategy and 12-month plan](https://app.notion.com/p/3d146bde34d981ae9b91ca850b6efcb9)
- [Proposed architecture in FigJam](https://www.figma.com/board/VMjj9CL9QY5rIaiFyKNggg?architecture=true)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Proprietary until an explicit licensing decision is recorded. This repository currently has no open-source license file. Sibling repositories [`hour-chain-solana`](https://github.com/witchinghourartcollective/hour-chain-solana) and [`hour-chain-filecoin`](https://github.com/witchinghourartcollective/hour-chain-filecoin) publish their own license statements; those do not apply here.
