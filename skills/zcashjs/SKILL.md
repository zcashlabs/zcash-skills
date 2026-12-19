---
name: zcashjs
description: Use when building, reviewing, or debugging JavaScript or TypeScript code that uses the @zcashlabs/zcash.js SDK, including chain queries, local wallets, proposals, NU8 Bonsai payments, sending, shielding, PCZT signing, sync, or payment recovery on Node, browsers, or React Native.
---

# Zcash JS

Identify the installed package version and platform (Node, browser, or React Native) before asserting behavior. The public surface is the release's `src/index.ts`, and the docs under `docs/api/` describe it: cite the exact version and source revision, not memory. The package is experimental; qualifying a claim means finding it in the current release, not in plans under `docs/planning` or `docs/research`.

As of 2026-12-17, npm `latest` is `2.0.1` across the 12 zcashjs packages; npm `next` is still the older `1.0.0-rc.1` on the three packages that carry that tag. No GitHub v2.0.1 tag or release existed at verification, while the npm line matches the repository's 2.0.1 changelog and package manifests. Version 2.0.1 carries NU8 in its Testnet preset at block 4,726,000 and Mainnet preset at block 3,685,000. Its upgrade documentation required devices on 2.0.0 to move to 2.0.1 before Mainnet reached that height, and the boundary has passed. Check [install and runtime](references/zcashjs.md#install-and-runtime) and the network rules before advising an install or upgrade.

Choose the client first: `createPublicClient` for JSON-RPC reads, `createLightClient` for lightwallet queries/streams, `createWalletClient` for local accounts, scanning, proposals, signing, and submission. Public and light clients never open a wallet; a wallet's queries read its own scanned state, not the chain.

Load [the SDK map](references/zcashjs.md) for the API surface and defaults, [storage and platforms](references/zcashjs.md#storage-and-platforms) before opening a wallet outside Linux Node, [the payment flow](references/zcashjs.md#propose-send-shield-and-recover) for propose/send/shield/recovery, and [NU8 and Bonsai payments](references/zcashjs.md#nu8-and-bonsai-payments) for post-quantum payment work. Load [zcash-nu8-bonsai](../zcash-nu8-bonsai/SKILL.md) for receiver, key, consent, privacy, and budget rules. Load [limits and security](references/zcashjs.md#limits-and-security) before promising a capability or handling secrets.

For payment work, treat `propose`, review, `send`, and `pending.wait` as the unit, and the operations journal as the recovery surface. A timed-out send is `unknown`, not failed: inspect `error.operationId`/`error.paymentState` and resume the recorded operation rather than building a replacement. An attached signer is required for spending; importing a mnemonic does not make the wallet ready to spend.

## Core workflow

1. Verify the SDK version, npm dist-tag if relevant, target network, endpoint protocol (JSON-RPC, gRPC, or gRPC-Web), and storage kind against the installed package.
2. Follow one full call path in the SDK's own docs before writing code: client construction, request, observation, and error surface.
3. For wallet flows, trace signer attachment, sync, proposal review, dispatch, and restart recovery through `accounts`, `operations`, and `pczt` before claiming a payment behavior.
4. Confirm platform limits before telling the user something works: persistent Node storage remains Linux-specific, browser endpoints need gRPC-Web plus CORS and deployed lazy assets, React Native requires a matching native package, and live browser/device round trips remain unqualified in the 2.0.1 docs.
5. For NU8, pin the network parameter document deliberately. Treat the 2.0.0 Mainnet `Nu8: null` preset as pre-upgrade state requiring the 2.0.1 rebind, not as current behavior, and do not infer Testnet support from a service merely being online.

## Review examples

- `await wallet.send(...)` timed out: the submission may have landed. Reopen the same database, list `wallet.operations`, and resume the recorded `operationId`; a fresh `send` with a new request ID can pay twice.
- `wallet.accounts.import({ mnemonic })` succeeded but `send` fails with `SIGNER_REQUIRED`: the returned signer starts unattached. `accounts.attachSigner` must return a binding whose `state` is `ready`.
- A browser wallet works in dev but cannot reach the endpoint in production: browser light clients need a gRPC-Web endpoint with CORS, and the bundler must emit the lazy WASM, worker, and any packaged proving assets alongside the app.
- `getBalance` returned a total but `propose` rejects: a displayed total is not spendable input selection; the proposal applies transaction policy, confirmations, freshness, and fee rules.
- A Bonsai payment without `allowBonsaiRecipient` or `allowTransparentRecipient` consent is supposed to fail before coins are reserved. Bonsai value is opt-in and never part of `amounts.total`; inspect `coverage` before calling it zero.
- A React Native over-the-air update that changes `@zcashlabs/zcash.js` without the matching native package can leave installed wallets failing with `PROTOCOL_MISMATCH` and detail `NATIVE_REVISION_MISMATCH`.

Report the package version, network, network parameter version or preset, storage kind, endpoint protocol, platform, and the exact error `code`/`detail`/`operationId` observed, not "it failed".
