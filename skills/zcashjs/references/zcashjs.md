# Zcash JS (`@zcashlabs/zcash.js`)

Map checked on 2026-12-17 against zcashjs `2.0.1`, the current npm `latest`, for install, networks, storage, payments, platforms, and upgrade behavior. No GitHub v2.0.1 tag or release existed at verification; the npm line matches the repository's 2.0.1 changelog and package manifests at commit `4610c63c`. npm `next` tags still point at the older `1.0.0-rc.1`; do not install it for new work. No `0.1.4` was published: its changelog entries shipped in `1.0.0-rc.1`. The package is experimental and fast moving: re-resolve every symbol and default below against the installed version's `src/index.ts`, `src/types.ts`, and `docs/api/` before asserting it. Anything under `docs/planning/` or `docs/research/` is a plan, not shipped API.

## Where behavior lives

| Task | Upstream source |
| --- | --- |
| Public exports and types | `src/index.ts`, `src/types.ts` |
| Install, ESM/Node requirements | `docs/api/installation.md`, `package.json` (`engines`, `type`) |
| Platform/storage/proving constraints | `docs/api/platforms.md` |
| Networks, amounts, identifiers | `docs/api/networks-amounts.md`, `src/network-parameters.ts` |
| Public/light client behavior | `docs/api/public-client.md`, `docs/api/light-client.md` |
| Wallet open/defaults/storage encryption | `docs/api/wallet-runtime.md` |
| Accounts, signers, mnemonics | `docs/api/accounts-signers.md` |
| Sync semantics | `docs/api/sync.md` |
| Proposals, send/shield, recovery | `docs/api/proposals.md`, `docs/api/send-shield.md`, `docs/api/operations.md` |
| Signing, PCZT | `docs/api/signing.md` |
| Errors, cancellation, cleanup | `docs/api/errors-lifecycle.md` |
| SDK and database upgrades | `docs/api/upgrading.md` |
| Security/privacy posture | `docs/api/security-privacy.md` |
| Full method inventory | `docs/api/reference.md` |
| Runnable examples | `docs/api/examples/*.ts`, `examples/browser/`, `examples/testnet/` |

The [API reference](https://zcashlabs.github.io/zcashjs/api/reference.html) groups exports by purpose; use it for orientation, then confirm signatures in `src/types.ts`.

## Install and runtime

- `npm install @zcashlabs/zcash.js` installs `2.0.1` (npm `latest`). Its `package.json` engine range is Node `>=22.3.0`; the platform documentation recommends Node `22.23.4+`, `24.22.1+`, or `26.12.1+` and warns that older Node 22.3+ runs with a `ZCASHJS_NODE_SECURITY` warning. ESM only (`"type": "module"`); TypeScript Node projects use `"module": "NodeNext"`.
- The 2.0.x line is one package for Node and browsers. React Native additionally installs native coverage with exactly one package per platform: `@zcashlabs/zcash.js-native` or `@zcashlabs/zcash.js-native-voting` for both platforms, or the matching `-android` and/or `-ios` package; never install two packages for the same platform. The two umbrella native packages, four platform packages, and two symbol packages all have npm `latest` `2.0.1` as of 2026-12-17. The SDK, `@zcashlabs/zcash.js-native`, and `@zcashlabs/zcash.js-voting` still have a `next` tag, each pointing at the older `1.0.0-rc.1`. The 2.0.1 React Native documentation still says to use `next`; treat that as stale documentation and install the same explicit version for the SDK and every native package.
- Sapling proving parameters are no longer inside the main SDK package. They are about 51 MB (`sapling-spend.params` plus `sapling-output.params`). Node downloads and caches them on first use. A browser fetches them on first use from a host the app names, because `download.z.cash` sends no CORS headers, or the app can supply them with `@zcashlabs/zcash.js-sapling-params` and `proving: packagedProving(saplingParams)`. React Native uses `downloadProvingParameters` with `nativeProving({ directory })` before its initial proof. Ironwood-only wallets never load them.
- The 2.0 line migrates wallet operation storage forward in place. The migration keeps existing operations, bytes, and retry history, but it cannot be undone: an older SDK then fails with `MIGRATION_REQUIRED`. Migrating a wallet created by an earlier version is still documented as not yet qualified; test a copy before shipping an upgrade.
- The React Native JavaScript bundle and native library must change together. An over-the-air update that changes the SDK without a matching native build can make installed wallets fail with `PROTOCOL_MISMATCH` and detail `NATIVE_REVISION_MISMATCH`.

## Storage and platforms

| Environment | Storage | Transport | Notes |
| --- | --- | --- | --- |
| Node | `{ kind: 'node-filesystem', path }` | native gRPC (light), JSON-RPC (public) | Persistent storage is Linux-specific through `/usr/bin/flock`; macOS/Windows persistent storage is not qualified |
| Browser (secure context) | `{ kind: 'browser-opfs', name }` | gRPC-Web + CORS (light), JSON-RPC + CORS (public) | OPFS storage can be encrypted with an application key; the complete live-browser send/receive round trip is not yet qualified |
| React Native | `{ kind: 'native-filesystem', path }` | native gRPC over HTTP/2 in the native library | New Architecture, React Native 0.79+ or Expo SDK 53+; live testnet sync/send on a device is not yet qualified |
| Any | `{ kind: 'memory' }` | - | Disposable; no restart recovery and no at-rest encryption |

- Persistent Node, browser OPFS, and React Native storage can be encrypted at rest with an application-supplied 32-byte key. Opening with the wrong key or without a required key fails with `STORAGE_KEY_MISMATCH`.
- Browser bundlers must emit the lazy WASM, worker, and any packaged proving assets and the app must deploy them. The qualified consumer check is a Vite build with `assetsInlineLimit: 0` and a non-root base (`examples/browser/`).
- One writer per database: a second owner can fail with `STORAGE_BUSY`. `memory` storage loses operation records at close.
- Endpoint shorthand `createWalletClient(endpoint, {...})` defaults: mainnet unless `network` is passed; Ironwood-only spend/change; 3 trusted plus 3 untrusted confirmations; no zero-conf shielding; ZIP-317 standard fee rule; expiry 80 blocks; proposal lock 20 blocks; shielding threshold 10,000 zatoshis; offline startup recovery. See `wallet-runtime.md` "Defaults" for the full table and confirm at the installed version.
- Component form `createWalletClient({ network, light, storage, ... })`: omitting `broadcaster`/`transactionPolicy` leaves submission unconfigured; `light` alone gives scanning, not sending.

## Clients and transports

- **Networks:** `defineNetwork()` selects mainnet; `'testnet'` explicit. In 2.0.1, presets are version-3 parameter documents with NU7 at Mainnet 3,543,405 and Testnet 4,465,026, plus NU8 at Testnet 4,726,000 and Mainnet 3,685,000. The preceding 2.0.0 Mainnet preset had `Nu8: null`; treat that as historical upgrade input, not current behavior. The SDK documentation says future upgrades require an updated SDK or an explicit matching network definition.
- Upgrades through NU6.3 match the bundled `zcash_protocol` 0.10.6. NU7 uses deployed heights that crate leaves unset. Custom network parameters are canonical strict JSON documents: all fields through `Nu6_3` are required; an explicit `Nu7` selects version 2; an explicit `Nu8` requires `Nu7` and selects version 3. Omitted later upgrades remain inactive in the exact encoded bytes.
- A custom schedule change is not a migration: opening an existing database under different bytes fails with `NETWORK_MISMATCH`. Built-in presets are the only exception. In 2.0.1, either earlier built-in Mainnet form (the version-2 document or the 2.0.0 version-3 `Nu8: null` document) rebinds directly to the current preset. The rebind is one-way and rewrites matching account birthdays. It is refused for cases including blocks stored at or above the newly added activation height under old rules, unexpected account birthdays, unused proposals, zero-expiry signed bytes, and unfinished work targeting activation or later, apart from narrowly documented retained work. Pre-upgrade operations keep the same operation ID, proposal, review commitment, reviewed branch, exact signed bytes, PCZTs, and attempt history, but work reviewed under the earlier document is never extended: signing, proving or exporting its PCZT, building or importing one, finalizing it, and native `send` fail `STALE_PROPOSAL`. Read `networks-amounts.md` and `upgrading.md` before opening production wallets across this boundary.
- **Amounts/IDs:** `parseZec`/`formatZec` keep bigint zatoshis (1 ZEC = 10^8); `txId`/`blockHash` validate display-order hex; `accountIndex`/`diversifierIndex` are typed validators. Pool names are `transparent`, `sapling`, and `ironwood`; `orchard` is not a selectable pool name.
- **Public client:** `createPublicClient(rpcUrl)` for `getTip`, block/header reads, transaction status, transparent UTXOs, tree reads, transaction watches, and broadcast. Credential-bearing URLs are rejected; use the `headers` callback.
- **Light client:** `createLightClient(endpoint, { network })`: lazy handshake validating chain label, Sapling height, branch ID, genesis, and protocol revision. Node uses native gRPC; browsers need gRPC-Web + CORS. React Native uses native gRPC over HTTP/2 by default and can use gRPC-Web with a supplied streaming `fetch`. Streams are inclusive ranges; stop a long one with an `AbortController` or `break` the loop; never pull the same iterator concurrently.
- **Transports:** `httpTransport(url, overrides)` is the JSON-RPC transport factory; `grpc(endpoint, opts)` is the lightwallet factory. `@zcashlabs/zcash.js/grpc-node` additionally exports `createGrpcNodeTransport` for explicit Node byte-transport use.
- **Status vocabulary:** tx status `notSeen|mempool|mined|offMainChain|unknown`; broadcast outcome `acknowledged|rejected|unknown`. `unknown` means the source cannot establish the result; it is neither success nor failure.
- `createZcashClient({ public, light, wallet })` groups existing same-network clients without new state.

## Wallet lifecycle

1. **Open** - storage is required; nothing silently becomes temporary. Opening does not generate a mnemonic, attach a signer, or start a scan.
2. **Account** - `accounts.import({ mnemonic, accountIndex, birthday })` returns `{ account, signer }` with the signer unattached; `accounts.create({ mnemonic })` needs a synced wallet (`targetReached`) or returns `SYNC_REQUIRED`. The SDK never generates or backs up the phrase; the app owns UTF-8 mnemonic bytes end to end.
3. **Signer** - `accounts.attachSigner` must reach `binding.state === 'ready'`. `accounts.restoreSigner` re-derives from the mnemonic against the stored index (`ACCOUNT_KEY_MISMATCH` on wrong material; view-only accounts reject `SIGNER_CAPABILITY_MISMATCH`). Restoration is supported by the bundled baseline runtime; previously reviewed external baseline and threaded runtime artifacts reject `METHOD_NOT_SUPPORTED`.
4. **Sync** - explicit `wallet.sync({ signal })`; check `targetReached`. `watchSync` shares background progress; `getSyncStatus` reads locally. Recovered legacy Orchard value appears in `amounts.total` and `amounts.unsupportedLegacy`, but 2.0.1 cannot spend or migrate it; do not treat total balance as spendable balance.
5. **Query** - `getBalance` (`amounts === null` means unavailable, not zero), `getHistory` (opaque cursor, `CURSOR_STALE` means restart), `getTransaction`, `listNotes`/`listUtxos` (`spendState: 'unspent'` is not a spendability verdict).
6. **Receive** - `addresses.next` commits exposure before returning; `current` is a read; `at` exposes an exact index. Ironwood-only UAs match the default policy.
7. **Close** - always `await wallet.close()`; dispose caller-owned signers, bindings, viewing handles, and PCZT handles separately.

## Propose, send, shield, and recover

- `wallet.propose({ accountId, to, amount, idempotencyKey })` binds inputs, outputs, fees, and consensus context; review it whole. `send({ proposal })` executes exactly what was reviewed. `operations.abandon` retires an unbuilt proposal; it cannot undo broadcast.
- `wallet.send({ accountId, to, amount, idempotencyKey })` plans, executes, dispatches, and returns a `PendingPayment`; dispatch is not inclusion. Reuse one request ID per intended payment; conflicting reuse fails with `IDEMPOTENCY_CONFLICT`.
- `pending.wait({ confirmations, timeoutMs, signal })` observes every required step; a timeout preserves `operationId` and payment state and does not cancel the payment. `wait` alone does not scan; drain `watchSync` concurrently.
- `wallet.shield` needs an explicit `transactionPolicy` admitting owned transparent inputs (`transparent: 'allow-owned'`, Ironwood change); the default policy rejects transparent inputs. `NOTHING_TO_SHIELD` is a real outcome, not a zero-value success.
- **Recovery:** the database retains operations, exact finalized bytes, and attempts. `operations.list`/`get`/`resume` rediscover work after reopen; `resume` rehydrates without signing or broadcasting. Startup policy: `offline`, `online`, or `online + rebroadcast` for only previously dispatched exact bytes within limits. Inspect `wallet.recovery.lastError` and deferred counts.
- **PCZT/external signing:** export is bound to the reviewed proposal and review commitment. A mismatched request or reply fails `PCZT_ASSOCIATION_MISMATCH`. Finalizing stores bytes but does not submit; broadcast submits the exact stored bytes through the operations journal.
- **Viewing without a wallet:** `accountFromViewingKey`, address decoding/selection, and viewing-key export are separate capabilities. Wallet `viewOnly` imports are tracking-only and never upgrade to spending.

## NU8 and Bonsai payments

From NU8, post-quantum v7 payments use the same `propose`, `send`, `broadcast`, `operations`, and recovery lifecycle as ordinary payments. Nothing is inferred: an ordinary payment stays a v6 payment unless explicit `funding` is passed.

| `funding` | Inputs | Recipients |
| --- | --- | --- |
| omitted or `'policy'` | the configured transaction policy (v6) | ordinary addresses |
| `'ironwood'` | the account's Ironwood notes | a Bonsai receiver only with `allowBonsaiRecipient: true` |
| `'bonsai'` | the account's discovered Bonsai coins | Ironwood; Bonsai with `allowBonsaiRecipient`; legacy transparent with `allowTransparentRecipient` |

Missing recipient consent fails `INVALID_ARGUMENT` with detail `RECIPIENT_CONSENT_REQUIRED`. `funding: 'ironwood'` to an ordinary address fails `UNSUPPORTED_POOL` with detail `UNSUPPORTED_ROUTE`. An ordinary proposal to a Bonsai-only recipient can fail `BONSAI_SEND_REQUIRED`. PQ payments in this API have one recipient and no memo. Bonsai and transparent receivers are publicly visible on chain, and the review must show the selected receiver and visibility.

Bonsai discovery is opt-in. `sync({ bonsai: { accounts, discovery: 'public' } })` runs it for the named accounts. `getBalance({ accountId, bonsai: true })` adds a separate `bonsai` value with `coverage`; it is never included in `amounts.total`. `coverage: 'incomplete'` means discovery has not completed at the current state, not zero balance. `getHistory({ accountId, bonsai: true })` keeps Bonsai movements outside ordinary `items` so value is not counted twice. Before submission, the engine re-checks discovery and funding against the light server's index, which must report `pqTransparentSupport`.

Bonsai funding signs with `bonsaiSigner` or externally through a PCZT v3 export/import flow. Exporting a request records exposure before returning it. `operations.abandon` on an exported request also needs `confirmNoExternalSignature: true`; a signed payment fails `ALREADY_SIGNED`. The 2.0.1 documentation quotes 250,000 zatoshis for a one-input Bonsai-to-Bonsai spend with change and 260,000 zatoshis for a one-input Bonsai-to-Ironwood spend, so small receipts can be unspendable after fees; always review the proposal fee. Treat those numbers as SDK behavior at this version, not consensus constants.

Signed Bonsai recovery is explicit in 2.0.1. On `wallet.send`, `wallet.broadcast`, or `pending.broadcast`, passing `bonsai: { accounts: [senderId], discovery: 'public' }` permits one public discovery pass for that funding account on that call; the documented use is after native `SYNC_REQUIRED` with confirmed no commit on a ready, never-attempted step. It can reveal the account's receivers to the light server, prior sync or recipient consent does not grant it, and startup recovery never requests it. If admission remains stale, inspect the retained operation and exact bytes rather than looping `send` or `broadcast` or signing a replacement.

For key derivation, receiver shape, signing budgets, privacy, and evidence requirements, load [zcash-nu8-bonsai](../../zcash-nu8-bonsai/SKILL.md).

## Errors and lifecycle

`isZcashError` narrows SDK failures; branch on `code` and `detail` (messages are diagnostic text, not API). Retry-relevant codes include `SYNC_REQUIRED`, `STALE_PROPOSAL`, `SIGNER_REQUIRED`, `PROVING_MATERIAL_REQUIRED`, `STORAGE_BUSY`, `CURSOR_STALE`, `OBSERVATION_UNAVAILABLE`, `ABORTED`/`TIMEOUT`, `RECOVERY_REQUIRED`, `MIGRATION_REQUIRED`, `PROTOCOL_MISMATCH`, `UNSUPPORTED_POOL`, and `INVALID_ARGUMENT`. `retryable` is not permission to replay a whole payment.

## Limits and security

Explicitly unqualified or absent at 2.0.1, so check `platforms.md` at your installed version before promising: persistent Node storage outside Linux; migrating a wallet created by an earlier SDK version; the complete live-browser send/receive round trip; managed artifact hosting; a persistent secret vault; a database backup API; remote proving; concrete hardware signer integration; live testnet sync/send on a React Native device. There is a documented closed-wallet `flock` backup procedure on Linux only.

Privacy posture: keep secrets out of URLs, logs, telemetry, and browser bundles. Viewing keys, memos, PCZTs, and operation records are sensitive even when they cannot spend. Address/UTXO lookups and broadcasts disclose interest to the endpoint; online recovery queries recorded transactions. Bonsai payments are transparent and publicly visible; do not describe them as shielded. Default UAs can expose transparent receivers; request shielded receivers explicitly where linking matters. Exported PCZTs are sensitive data.

## Review examples

- "Send retried after crash paid twice" means the second call had a new `idempotencyKey` or bypassed the operations journal. Correct path: reopen, `operations.list`, and resume the recorded `operationId`.
- "Wallet opens but `send` needs a signer" means import returned an unattached signer; also check the app never generated a mnemonic to send, because the SDK does not.
- "Browser wallet cannot fetch" means the endpoint speaks native gRPC rather than gRPC-Web, CORS blocks the origin, or the bundler did not deploy lazy assets.
- "An app on 2.0.0 will keep working after Mainnet NU8" conflicts with the 2.0.1 upgrade documentation: devices needed 2.0.1 before Mainnet block 3,685,000, and that boundary has passed, so a device still on 2.0.0 reads Mainnet through the pre-NU8 network document. The fact that v5 and v6 formats remain valid does not exempt a wallet pinned to the wrong network document or consensus branch.
- "Bonsai balance is zero" can be wrong because Bonsai is opt-in. Inspect `coverage` from `getBalance({ bonsai: true })` and the light server's `pqTransparentSupport` capability.
- "A Bonsai receipt cannot be spent" can be a fee problem. Review the exact proposal and current engine fee rather than treating the displayed receipt as spendable.

## Sources

Last verified: 2026-12-17.

- [zcashjs 2.0.1 changelog](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/CHANGELOG.md): Mainnet NU8 preset and rebind rules, NU8 Testnet presets, payment lifecycle, operation storage, package split, and React Native changes
- [zcashjs 2.0.1 package.json](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/package.json): version 2.0.1, ESM, Node engine range
- [zcashjs 2.0.1 networks and amounts](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/networks-amounts.md): version-3 presets, NU8 at Testnet 4,726,000 and Mainnet 3,685,000, rebind rules
- [zcashjs 2.0.1 platforms](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/platforms.md): Node security versions, storage, encryption, proving parameters, React Native, current limits
- [zcashjs 2.0.1 send and shield](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/send-shield.md): Bonsai funding, consent, visibility, `pqTransparentSupport`, fee quotes, opt-in balance/history
- [zcashjs 2.0.1 operations](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/operations.md): signed Bonsai recovery and exact-bytes submission rules
- [zcashjs 2.0.1 receive addresses](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/receive-addresses.md): ordinary receiver defaults, Bonsai address issue, discovery, provisioning
- [zcashjs 2.0.1 accounts and signers](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/accounts-signers.md): restore behavior, unsupported legacy Orchard value
- [zcashjs 2.0.1 wallet runtime](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/wallet-runtime.md): defaults, storage, encryption
- [zcashjs 2.0.1 upgrading](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/upgrading.md): forward-only migrations, Mainnet NU8 rebind, and React Native revision matching
- npm registry metadata read on 2026-12-17: all 12 zcashjs packages have `latest` 2.0.1; the SDK, `@zcashlabs/zcash.js-native`, and `@zcashlabs/zcash.js-voting` have `next` 1.0.0-rc.1
