# hOUR Chain node (devnet scaffold)

Based on the `cosmos/evm` v0.7.0 `evmd` example (SDK v0.54.3, CometBFT v0.39.3, ibc-go v11). See docs/ADR-0005.

```sh
go build -o build/hourd ./cmd/evmd   # Go 1.26.0+ (see go.mod)
go test ./...
PATH=$PWD/build:$PATH ./devnet.sh --no-install -y
```

chain-id `hour_9000-1`, EVM chain id 9000, denom `ahbc`; JSON-RPC on :8545.

This script uses known development mnemonics and a test keyring. Do not expose it to the Internet, reuse its keys for value, or overwrite an existing chain home. Build and deployment/IBC gates are tracked in `../docs/LIVE-READINESS.md`.

The inherited CLI currently displays `evmd` and defaults to `~/.evmd`; `devnet.sh` explicitly uses `~/.hourd`. Always pass the intended `--home` when deploying or inspecting a node. Do not move an existing chain home implicitly.
