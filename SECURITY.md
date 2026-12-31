# Security

hOUR Chain is pre-alpha. It is not audited, has no public testnet or mainnet, and must not be used to move real funds.

## Reporting a vulnerability

Email [mirrorz@mirrorizm.com](mailto:mirrorz@mirrorizm.com) with a description of the issue, the affected path or commit, and steps to reproduce. Do not open a public GitHub issue for an unpatched vulnerability.

Please include only the minimum information needed to reproduce the problem. Do not send private keys, seed phrases, or production credentials.

## Scope notes

- Never commit secrets, private keys, wallet material, or production credentials.
- [`chain/devnet.sh`](chain/devnet.sh) and the inherited testnet helpers use well-known development mnemonics and a test keyring. Those keys are for a local single-node devnet only. Do not reuse them for value, and do not expose that node to the Internet.
- GCUL integration-testing accounts listed in [docs/GCUL-INTEGRATION-TESTING.md](docs/GCUL-INTEGRATION-TESTING.md) are no-value test accounts. Signing keys for those accounts are held in Cloud KMS, not in this repository.
- Fund-moving automation defaults to simulation and explicit approval.

## Supported versions

There is no supported production release. Security reports are handled against the current `main` branch.
