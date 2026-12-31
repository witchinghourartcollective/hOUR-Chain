# Contributing

hOUR Chain is pre-alpha protocol software maintained by Witching Hour Music. This repository is proprietary until an explicit licensing decision is recorded (see [README.md](README.md)). Opening a pull request does not grant an open-source license.

## Before you change anything

1. Read [SPEC.md](SPEC.md), [TRUST-MODEL.md](TRUST-MODEL.md), and [THREAT-MODEL.md](THREAT-MODEL.md).
2. If you touch `SPEC.md` or `specs/event-envelope.schema.json`, run `python3 specs/check-conformance.py`.
3. Do not commit secrets, private keys, seed phrases, wallet material, `.env` files, or production credentials.
4. Do not change on-chain addresses, contract IDs, or deployment config unless that is the explicit purpose of the change.
5. Keep implementation status honest. Do not describe a component as deployed, audited, or live-value unless that is evidenced.

## Local checks

Requires Node.js 24.7+, Python 3, and Go 1.26.0+ for the chain scaffold.

```sh
npm ci
npm run check
cd chain && gofmt -l . && go build -o build/hourd ./cmd/evmd && go test ./...
```

`gofmt -l .` should print nothing.

## Pull requests

- Keep runtime behavior, public APIs, smart-contract logic, and on-chain addresses unchanged unless the pull request is meant to change them.
- Update the README or package README when implementation status changes.
- Pair documentation changes: an ADR, the spec, and a package README should not disagree about what exists.
