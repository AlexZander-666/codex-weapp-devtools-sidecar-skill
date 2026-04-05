# Project Commands

Use these commands in this order.

## DevTools Status

```powershell
node scripts/wechat-devtools-cli.mjs status
```

Use this to inspect the cached `.cli` and `.ide` ports and decide which service port is actually reachable.

## Safe Build For Sidecar Verification

```powershell
pnpm exec uni build -p mp-weixin
```

Prefer this for sidecar work when `dist/dev/mp-weixin` may be stale or locked. The wrapper `pnpm run build:mp-weixin` also tries to sync into `dist/dev/mp-weixin`, which can fail with `EBUSY` if DevTools holds the directory open.

## DCloud DevTools Open Helper

```powershell
node scripts/mp-weixin-open-auto.mjs
```

Use this only for the DCloud automator chain. Do not assume this preserves a `weapp-dev-mcp` sidecar session.

## Sidecar PoC Client

The repo-local PoC client lives under:

```text
.tmp/weapp-dev-mcp-poc/client/run-poc.mjs
```

Use it only as a local verification harness. Its expected connection mode is `connect` with `ws://127.0.0.1:9420`.

## Source Validation

```powershell
node --test tests/danan/familyHistoryEditInputStructure.node.test.mjs
node --test tests/danan/familyHistoryEditLoadFallback.node.test.mjs
pnpm run type-check
pnpm run check:wxs
```

Run these before claiming the page is fixed.
