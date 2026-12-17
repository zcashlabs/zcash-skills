# Versioned facts

Single source of truth for version- and date-sensitive claims used by the
skills. When upstream changes one of these, update the value **and** the
`verified` date here, then run `python3 docs/check-facts.py` to find skill text
that disagrees. `pattern` is a Python regex — the checker flags any repo `.md`
file whose match text differs from `value`.

## Protocol / network upgrades

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Most recent settled Mainnet upgrade | NU7 (activated at height 3,543,405 on 2026-11-06 02:34 UTC) | 2026-12-17 | [zcash/zips README.rst](https://github.com/zcash/zips/blob/main/README.rst) "Settled Mainnet Network Upgrade", [ZIP 259](https://zips.z.cash/zip-0259) |
| NU7 status | Final; activation heights Testnet 4,465,026, Mainnet 3,543,405; `NSM_REISSUANCE_HEIGHT` Testnet 7,305,222, Mainnet 8,939,664 | 2026-12-16 | [ZIP 259](https://zips.z.cash/zip-0259) |
| NU8 status | Active on public Testnet from block 4,726,000 and on Mainnet from block 3,685,000. ZIP 280 (Deployment of the NU8 Network Upgrade) is Draft, created 2026-12-04; consensus branch ID `0x42E13092`; min network protocol version Testnet `170200` / Mainnet `170210`; v7 transactions (ZIP 248, Draft) added, v5 and v6 stay valid | 2026-12-17 | [ZIP 280](https://zips.z.cash/zip-0280) |
| NU8 contents | ZIP 219 (no new value into Sapling), ZIP 248 (v7 format), ZIP 233, ZIP 2002, ZIP 1018, and an update to the Final ZIP 239 relay rules. Post-quantum transparent ZIPs 273, 274 and 333 are numbered Draft ZIPs in the zcash/zips index; they are no longer merely open pull requests | 2026-12-16 | [ZIP 280](https://zips.z.cash/zip-0280), [ZIP 219](https://zips.z.cash/zip-0219), [ZIP 273](https://zips.z.cash/zip-0273), [ZIP 274](https://zips.z.cash/zip-0274), [ZIP 333](https://zips.z.cash/zip-0333) |
| NU8 support ZIP statuses | ZIPs 219, 248, 273, 274, 333, 233, 2002, and 1018 are Draft; ZIP 239 is Final; ZIP 374 is Revision 0 Draft | 2026-12-17 | [zcash/zips files](https://github.com/zcash/zips/tree/main/zips) |
| Ironwood quantum recoverability | ZIP 2005 Final; live with the Ironwood pool since NU6.3; does not by itself make Zcash quantum secure | 2026-12-16 | [ZIP 2005](https://zips.z.cash/zip-2005) |
| ZIP 223 (20-second blocks) | Draft; block spacing stays 25 s (ZIP 218) | 2026-12-16 | [ZIP 223](https://zips.z.cash/zip-0223) |
| NU7 transaction versions / Sprout | v4 invalid from NU7, v5 and v6 valid; Sprout funds unspendable (not burned; "may never be re-enabled") | 2026-12-16 | [ZIP 2003](https://zips.z.cash/zip-2003), ZIP 259 |
| NU7 consensus branch ID | `0x77190AD9` | 2026-12-16 | ZIP 259 |
| NU7 min network protocol version | Testnet `170180` / Mainnet `170190` | 2026-12-16 | ZIP 259 |
| NU7 block spacing / shielded action limits | 25 s; global 330, Orchard 330, Ironwood 330, Sapling 300 I/O, Sprout 0 | 2026-12-16 | [ZIP 218](https://zips.z.cash/zip-0218) (Final) |
| NU7 default expiry delta guidance | 120 blocks (was 40; about 50 minutes wall-clock), non-consensus | 2026-12-16 | ZIP 218 |
| NU6.3 activation heights | Mainnet 3,428,143; Testnet 4,134,000 | 2026-12-16 | ZIP 258 (Final) |
| NU6.3 consensus branch ID | `0x37A5165B` | 2026-12-16 | ZIP 258 |
| NU6.3 min network protocol version | `170160` (both networks; last shared value because ZIP 204 requires distinct values from NU7) | 2026-12-16 | ZIP 258 |
| ZIP 316 (Unified Addresses) | Revision 0 active; Revision 1 withdrawn; Revision 2 draft; 2026-12-10 clarification covers mixed-case rejection, all-uppercase handling, final padding bits, and lowercase HRP padding | 2026-12-17 | [ZIP 316](https://zips.z.cash/zip-0316) |
| ZIP 317 (conventional fee) | Rev 0 active; Rev 1 (Ironwood contribution) active, enacted at NU6.3; Rev 2 Proposed (`marginal_fee` 1,000, `weight_ratio_cap` 10). Rev 3 applies from NU8; the zcash/zips index marks it Proposed while `zip-0317.rst` marks it Draft, an upstream inconsistency verified on this date | 2026-12-17 | [ZIP 317](https://zips.z.cash/zip-0317) |
| ZIP 374 (PCZT) | Revision 0 Draft; PCZT v3 is the only PCZT version that can carry a v7 transaction, and it carries no other transaction version | 2026-12-17 | [ZIP 374](https://zips.z.cash/zip-0374) |
| ZIP 239 relay update | ZIP 239 remains Final; ZIP 248 specifies changes to its terminology and relay rules so v5 and later transactions, including v7, use `MSG_WTX` without a new inv type or peer protocol version | 2026-12-16 | [ZIP 239](https://zips.z.cash/zip-0239), [ZIP 248](https://zips.z.cash/zip-0248) |
| ZIP 320 (TEX addresses) | Active; `tex`/`textest` HRP, Bech32m P2PKH re-encode | 2026-12-16 | [ZIP 320](https://zips.z.cash/zip-0320) |
| ZIP 321 (payment URIs) | Active | 2026-12-16 | [ZIP 321](https://zips.z.cash/zip-0321) |

## Node and wallet software

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Zakura latest stable release | v1.10.0 (released 2026-12-14); schedules Mainnet NU8 at block 3,685,000, advertises protocol 170210, support ends after block 3,728,739 | 2026-12-17 | [Zakura v1.10.0](https://github.com/zakura-core/zakura/releases/tag/v1.10.0) |
| Zakura newest pre-release | v1.10.1 (published 2026-12-15), marked pre-release; support ends after block 3,728,739; moves post-quantum verification dependencies to Common 7.0.0, Zcash Script 0.0.4, and Bonsai 0.4.0, and moves the managed sidecar to zcashd v1.4.1 | 2026-12-17 | [Zakura v1.10.1](https://github.com/zakura-core/zakura/releases/tag/v1.10.1) |
| Zakura Testnet NU8 correction floor | v1.9.3 or newer; it carries the corrected v7 transparent authorization commitment | 2026-12-17 | [Zakura v1.9.3](https://github.com/zakura-core/zakura/releases/tag/v1.9.3) |
| Zebra latest release | v8.0.1 (2026-12-16); v8.0.0 and v8.0.1 both follow NU8 on Mainnet from block 3,685,000, advertise protocol 170210, and end Mainnet support after block 3,777,123; v8.0.1 is a drop-in upgrade that keeps the v30 database and makes peer reconnection more reliable | 2026-12-17 | [Zebra v8.0.1](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.1) |
| Zebra 8.0.0 release candidates | rc.0 and rc.1 were release candidates; rc Mainnet support stops after block 3,680,355, and the release notes tell even rc.1 Mainnet nodes to upgrade because the candidates cannot follow NU8 | 2026-12-17 | [Zebra v8.0.0](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0), [Zebra v8.0.0-rc.1](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0-rc.1) |
| Zebra state migration | v29 state moves to v30 on first start without resync for a node on the correct chain; downgrade unsupported; direct database consumers upgrade together | 2026-12-17 | [Zebra v8.0.0](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0) |
| Zebra v8 relay and mining policy | from NU8 it counts one ZIP 317 logical action per 800 bytes of post-quantum input data, reducing the single-key post-quantum spend minimum to 4,000 zatoshis; it treats unmined transactions over 320,000 bytes as non-standard and allows a post-quantum input to spend an unmined post-quantum output | 2026-12-17 | [Zebra v8.0.0](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0) |
| Zakura zcashd-compat sidecar | stable v1.10.0 pins zcashd v1.4.0 and image `zakuracore/zcashd:v1.4.0`; the v1.10.1 pre-release pins zcashd v1.4.1 and says settling a PQ transparent payment no longer requires an unlock to derive another key; externally managed sidecars must run a compatible version from NU8 activation, which has passed on both public networks; the v1.10.1 document says versions older than v1.4.0 lose connection at activation | 2026-12-17 | `zakura` repo `docs/zcashd-compat.md` at v1.10.0 and v1.10.1 |
| lightwalletd latest release | v0.7.0 is the latest release; it adds NU8 support and its notes say v0.6.3 and earlier stop syncing at Mainnet activation block 3,685,000. It parses ZIP 248 v7 transactions, serves compact PQ inputs and outputs in `pqVin`/`pqVout` gated on `pqCompactSupport`, with `GetLightdInfo` also reporting lightwallet-protocol v0.7.0; it accepts single-receiver PQ Unified Addresses in the transparent address methods, and reports `pqTransparentSupport` only while a `getaddressbalance` probe of the backing node with a zero-commitment PQ address succeeds | 2026-12-17 | [lightwalletd v0.7.0](https://github.com/zcash/lightwalletd/releases/tag/v0.7.0), [lightwalletd changelog](https://github.com/zcash/lightwalletd/blob/master/CHANGELOG.md) |
| Zallet latest release | v0.1.0-beta.5 (2026-12-17) follows NU8 on Mainnet from height 3,685,000 and on Testnet from height 4,726,000, reports the v7 coinbase bundle as a `coinbase` object in `getrawtransaction` and `decoderawtransaction`, selects inputs within the 320,000-byte ZIP 273 relay limit, and rejects Sapling outputs mixed with inputs from outside the Sapling pool from NU8; the `zallet-zebra` backend is built against the Zebra 8.0.0 crates (zebra-state 22, zebra-rpc 25, zebra-chain 20) reading state format v30 | 2026-12-17 | [Zallet v0.1.0-beta.5](https://github.com/zcash/zallet/releases/tag/v0.1.0-beta.5), [Zallet changelog](https://github.com/zcash/zallet/blob/main/CHANGELOG.md), [zallet-zebra changelog](https://github.com/zcash/zallet/blob/main/backends/zebra/CHANGELOG.md) |
| Zinder latest and NU8 support | v0.43.0 is the latest release at verification; it keeps the compact post-quantum transparent inputs and outputs with `pqCompactSupport` that v0.41.0 added, and that compact capability is independent of `pqTransparentSupport`, which the compatibility guide defines as true only for RocksDB `wallet` serving with an admitted wallet projection, transaction bodies, and NU8 schedule. RocksDB `light-wallet` deployments restart without a rebuild, RocksDB `wallet` and `explorer` deployments rebuild the wallet projection from schema 5 to 6, and PostgreSQL deployments rebuild the canonical store from schema 12 to 13; the PostgreSQL `wallet` preset is not production-ready | 2026-12-17 | [Zinder v0.43.0](https://github.com/ZcashFoundation/zinder/releases/tag/v0.43.0), [lightwalletd compatibility guide](https://github.com/ZcashFoundation/zinder/blob/v0.43.0/docs/reference/lightwalletd-compatibility.md) |
| librustzcash NU8 releases | `zcash_protocol` 0.12.1 sets the NU8 heights, `zcash_primitives` 0.32.1 implements the ZIP 248 v7 format, `zcash_transparent` 0.13.1 adds PQ inputs, outputs, verification, and signing, `zcash_address` 0.15.1 parses the ZIP 273 receiver, and `zcash_keys` 0.18.1 adds ZIP 333 derivation and a PQ signer. The integration line is now released rather than split: `zcash_client_backend` 0.26.0 adds PQ balances, PQ transfers, receiver requests, and a `zip-48` feature, `zcash_client_sqlite` 0.24.0 adds PQ receiver provisioning and history columns, and `pczt` 0.11.0 adds the `v3` module carrying v7 transactions with explicit fee, ZIP 233 amount, and PQ inputs and outputs | 2026-12-17 | librustzcash changelogs for [zcash_protocol](https://github.com/zcash/librustzcash/blob/main/components/zcash_protocol/CHANGELOG.md), [zcash_primitives](https://github.com/zcash/librustzcash/blob/main/zcash_primitives/CHANGELOG.md), [zcash_transparent](https://github.com/zcash/librustzcash/blob/main/zcash_transparent/CHANGELOG.md), [zcash_address](https://github.com/zcash/librustzcash/blob/main/components/zcash_address/CHANGELOG.md), [zcash_keys](https://github.com/zcash/librustzcash/blob/main/zcash_keys/CHANGELOG.md), [zcash_client_backend](https://github.com/zcash/librustzcash/blob/main/zcash_client_backend/CHANGELOG.md), [zcash_client_sqlite](https://github.com/zcash/librustzcash/blob/main/zcash_client_sqlite/CHANGELOG.md), and [pczt](https://github.com/zcash/librustzcash/blob/main/pczt/CHANGELOG.md) |
| Zakura Common crates | the 7.0.0 coordinated stable release carries the NU8 pieces: `zakura-protocol` sets the NU8 branch constant and activation heights, `zakura-primitives` carries v7 and PQ transparent transaction primitives, and `zakura-address` plus `zakura-keys` carry ZIP 316 Revision 2 and PQ receiver handling | 2026-12-17 | [zakura-core/common workspace](https://github.com/zakura-core/common/blob/910a12672edf5c8610c78c5b166e32cf5b4adea5/Cargo.toml) and changelogs for [zcash_protocol](https://github.com/zakura-core/common/blob/910a12672edf5c8610c78c5b166e32cf5b4adea5/crates/zcash_protocol/CHANGELOG.md), [zcash_primitives](https://github.com/zakura-core/common/blob/910a12672edf5c8610c78c5b166e32cf5b4adea5/crates/zcash_primitives/CHANGELOG.md), [zcash_address](https://github.com/zakura-core/common/blob/910a12672edf5c8610c78c5b166e32cf5b4adea5/crates/zcash_address/CHANGELOG.md), and [zcash_keys](https://github.com/zakura-core/common/blob/910a12672edf5c8610c78c5b166e32cf5b4adea5/crates/zcash_keys/CHANGELOG.md) |
| Zakura wallet library release candidates | `zakura-pczt`, `zakura-client-backend`, `zakura-client-sqlite`, and `zakura-wallet-lib` are at 0.2.0-rc.8 while `zakura-pq-keys` remains at 0.2.0-rc.7; their changelogs describe PCZT v3, PQ transparent keys, discovery, and payment support as release-candidate implementation work, not a stable wallet API | 2026-12-17 | [zakura-core/wallet-libraries](https://github.com/zakura-core/wallet-libraries) package manifests and changelogs for [pczt](https://github.com/zakura-core/wallet-libraries/blob/main/librustzcash/pczt/CHANGELOG.md), [client backend](https://github.com/zakura-core/wallet-libraries/blob/main/librustzcash/zcash_client_backend/CHANGELOG.md), [client sqlite](https://github.com/zakura-core/wallet-libraries/blob/main/librustzcash/zcash_client_sqlite/CHANGELOG.md), and [pq keys](https://github.com/zakura-core/wallet-libraries/blob/main/zakura/pq-keys/CHANGELOG.md) |

## Thus Spoke Zakura (`zcashlabs/thus-spoke-zakura`)

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Workspace version | `0.5.1` | 2026-12-17 | `Cargo.toml` |
| Default runtime | native since v0.5.0; `start --docker` for Docker images; source builds need `build --dev` + `start --docker` or `--runtime-dir` | 2026-11-26 | `AGENTS.md`, `CHANGELOG.md` |
| Packages / binary | `ths-cli`, `ths-server`; package `thus-spoke-zakura`, binary `ths` | 2026-10-02 | `Cargo.toml` |
| Rust toolchain | `1.98.0` (`rust-toolchain.toml`); Node `24` for `web/` | 2026-10-02 | `rust-toolchain.toml`, `ci.yml` |
| Pinned node image | `zakuracore/zakura:1.7.0` (`ZAKURA_IMAGE` in `runtime/images.rs`, Docker runtime); native bundle builds `zakurad` from `zakura_commit` `c572f8faf88e58dcaefd80ec8e4ed05f2d8643b6`, the Zakura `v1.7.0` tag commit | 2026-11-26 | `crates/ths-cli/src/runtime/images.rs`, `native/runtime.json` |
| App / lightwalletd images | `ghcr.io/zcashlabs/thus-spoke-zakura-app`, `-lightwalletd` | 2026-10-16 | `crates/ths-cli/src/runtime/images.rs`, `release.yml` |
| Wallet crate pins | `zakura-{keys,primitives,proofs,orchard,sapling-crypto,transparent,zip321} = 4.0.0`; `zakura-client-{backend,sqlite} = 0.1.0-rc9.4`; no direct `zakura-pczt` pin (PCZT via the `zakura-primitives` `pczt` feature); imported under `zcash_*` aliases. Upstream pins, not crates.io latest | 2026-11-26 | `crates/ths-server/Cargo.toml` |
| Account layout | accounts `1..=5` user-facing; account `6` treasury/miner | 2026-10-02 | `db.rs` |
| Default loopback ports | dashboard `32805`, RPC `18232`, lightwalletd `9067`, P2P `18233` (+offset stride 10) | 2026-10-16 | `crates/ths-cli/src/runtime/instance.rs` |
| Shielded pool | Ironwood; `orchard` rejected as destination pool post-NU6.3 | 2026-10-02 | `crates/ths-server/src/api/payments.rs`, `wallet/payments.rs` |
| Wallet DB schema names | `ext_tsz_*` — intentionally kept for migration stability despite the crate rename | 2026-10-16 | `crates/ths-server/src/wallet/journal.rs`, `wallet/recovery.rs` |
| Dev API env var | `THS_DEV_API` (not `TSZ_DEV_API`) | 2026-10-02 | `AGENTS.md` |
| Regtest NU activation | NU5–NU6.3 at height 1 in generated `zakurad.toml`; NU7 at the instance's stored height (`DEFAULT_NU7_ACTIVATION_HEIGHT = 1`, `ths start --nu7-height`), mirrored by `regtest_network_with_nu7` | 2026-11-26 | `crates/ths-server/src/bootstrap/config.rs`, `network.rs` |
| Address-faucet idempotency | `faucet_address` requires a key; `claim_address_faucet` persists to `address_faucets`; replay resumes the operation; `activities`/`address_faucets` share one key space (`IdempotencyConflict`) | 2026-10-16 | `crates/ths-server/src/api/payments.rs`, `db/address_faucet.rs`, `db/activity.rs`, `payments/progression.rs` |
| Address-faucet replay tests | `confirmed_address_faucet_replays_without_sending_a_second_payment`, `address_faucet_replay_survives_restart_and_rejects_conflicting_intents`, `address_faucet_reconciles_the_original_txid_after_a_lost_broadcast_response` | 2026-10-16 | `crates/ths-server/tests/unit/api/payments/tests.rs`, `tests/unit/db/address_faucet/tests.rs`, `tests/unit/payments/submission/tests.rs`; pair legacy adapter tests with production progression tests |
| CI live cases | `activity_recovery` selects seven: `broadcast_recovers_after_auto_mine_failure`, `concurrent_identical_sends_have_one_chain_effect`, `address_faucet_retry_after_server_restart_pays_each_destination_once`, `queued_send_retry_survives_lost_response_and_restart`, `queued_external_faucet_retry_survives_lost_response_and_restart`, `reorg_and_rollback_preserve_canonical_wallet_and_payment_state`, `external_ironwood_memo_is_recovered_by_receiving_wallet_sync`; the 10k-block workload is not selected | 2026-10-27 | `.github/workflows/ci.yml` |
| Chain SSE invalidation | status, blocks, mempool, block, transaction, wallet-transaction, address | 2026-10-27 | `web/src/hooks/useServerEvents.ts` `TOPICS.chain` |
| Runtime / payment orchestration owners | `runtime/startup.rs::start_owned`; `payments/progression.rs::payment_confirmation_loop` | 2026-10-16 | `crates/ths-cli/src/runtime/startup.rs`, `crates/ths-server/src/payments/progression.rs` |

## Zcash JS (`zcashlabs/zcashjs`)

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Package | all 12 zcashjs npm packages have `latest` `2.0.1`; `next` remains the older `1.0.0-rc.1` on `@zcashlabs/zcash.js`, `@zcashlabs/zcash.js-native`, and `@zcashlabs/zcash.js-voting`; no `0.1.4` was published; no GitHub v2.0.1 tag or release existed at verification, while the npm line matches the repository's 2.0.1 changelog and package manifests | 2026-12-17 | npm dist-tags, [2.0.1 changelog at commit 4610c63](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/CHANGELOG.md) |
| Node engine | `>=22.3.0` in 2.0.1 `package.json`; platform docs recommend Node `22.23.4+`, `24.22.1+`, or `26.12.1+`, with older Node 22.3+ warning | 2026-12-17 | `package.json` `engines`, `docs/api/platforms.md` |
| Bundled consensus and presets | `zcash_protocol` `0.10.6` through NU6.3; 2.0.1 presets are version-3 documents with NU7 at Mainnet 3543405 and Testnet 4465026 plus NU8 at Testnet 4726000 and Mainnet 3685000; the earlier 2.0.0 Mainnet preset had `Nu8: null` | 2026-12-17 | `docs/api/networks-amounts.md` |

## Sprout→Sapling migration tool (zcashd docs, historical)

The tool no longer has a live use: zcashd halted at block 3,417,100 on 2026-07-18
([end-of-life notice](https://zcash.github.io/zcash/user/end-of-life.html)), and
from NU7 Sprout funds are unspendable (ZIP 2003). The rows record what the doc
says, for reading old migration output.

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Available since | zcashd `2.0.5-2` | 2026-11-26 | [Sprout-to-Sapling Migration](https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html) |
| Batch cadence | up to 5 transactions whenever the blockchain reaches a 500-block-height interval | 2026-11-26 | same page |
| End condition | auto-disables when the wallet's Sprout balance falls below 0.01 ZEC | 2026-11-26 | same page |

## Machine-checkable facts

Each block maps a `pattern` (regex appearing in repo docs) to the canonical
`value`. A doc line is stale when the match does not contain the value after
normalisation (backticks, commas, spaces and case ignored) — a pattern may match
a span around the value, but a truncated value never passes. Without a `pattern`,
only the verification date and optional upstream oracle are checked. Keep one
`pattern` per fact; make it match the whole token
(e.g. `name:version`). A block may instead set `kind: forbid` (no `value`
needed): every match of the pattern is then a stale-claim failure — use this
for "X does not exist / X is not required" statements that upstream has since
made false. With `negation: true`, a forbid match inside a negated sentence
("X is *not* a consensus rule") is skipped, so the fact can cover claims that
correct prose correctly denies.

A block can also name its oracle: `upstream` is a raw URL of the file that
states the value, and `extract` is a regex whose first group captures it.
`python3 docs/check-facts.py --upstream` compares every oracle with `value` by
exact normalised equality, and the PR fact check uses the same oracles for the
lines a PR changes. Prefer an oracle whenever the value lives in a parseable
upstream file — this works for `.rst` ZIP sources as well as `.md`.
`upstream` must point at an allowed host, and GitHub URLs only count when the
repo owner is an official org — see `ORACLE_HOSTS`/`GITHUB_SOURCE_OWNERS` in
`docs/check-facts.py`.

For unordered source lists, set `extract_all: true`: every first capture is
collected into a comma-separated set and compared without regard to order. Use
this for selected CI case names. A `coverage` regex scopes extraction to each
selector line; every scope must yield exactly one capture or verification is
incomplete, including partially changed selector syntax. Behavioral oracles may omit `pattern` and
compare a source expression or owning symbol directly. Changed expressions or
case sets are drift; moved files and unrecognized formats leave verification
incomplete. A source-text oracle detects change for review; it does not prove
runtime behavior.

Exit statuses: `0` means the requested checks completed without contradictions,
`1` means a contradiction or invalid definition, and `2` means upstream
verification was incomplete. Without `--upstream`, `0` establishes local claim
consistency only. The nightly workflow reports and fails incomplete verification;
the PR claim report keeps its advisory policy and labels unverified rows.

```facts
id: ths-ci-live-cases
value: address_faucet_retry_after_server_restart_pays_each_destination_once, broadcast_recovers_after_auto_mine_failure, concurrent_identical_sends_have_one_chain_effect, external_ironwood_memo_is_recovered_by_receiving_wallet_sync, queued_external_faucet_retry_survives_lost_response_and_restart, queued_send_retry_survives_lost_response_and_restart, reorg_and_rollback_preserve_canonical_wallet_and_payment_state
verified: 2026-10-19
source: .github/workflows/ci.yml — exact ignored live selections
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/.github/workflows/ci.yml
extract: --exact\s+([A-Za-z_][A-Za-z0-9_]*)
extract_all: true
coverage: ^.*--ignored\b.*$
```

```facts
id: ths-chain-invalidation
value: [[...queryKeys.status], ['blocks'], [...queryKeys.mempool], ['block'], ['transaction'], ['wallet-transaction'], ['address']]
verified: 2026-10-27
source: web/src/hooks/useServerEvents.ts — TOPICS.chain expression
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/web/src/hooks/useServerEvents.ts
extract: ^  chain:\s*(\[\s*\n(?:    .*\n)+?  \]|\[[^\n]*\]),$
```

```facts
id: ths-runtime-startup-owner
value: start_owned
verified: 2026-10-16
source: crates/ths-cli/src/runtime/startup.rs — production startup entry
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/crates/ths-cli/src/runtime/startup.rs
extract: ^\s*fn (start_owned)\(
```

```facts
id: ths-payment-worker-owner
value: payment_confirmation_loop
verified: 2026-10-16
source: crates/ths-server/src/payments/progression.rs — background payment progression
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/crates/ths-server/src/payments/progression.rs
extract: ^pub\(crate\) async fn (payment_confirmation_loop)\(
```

```facts
id: zakura-image
value: zakuracore/zakura:1.7.0
pattern: zakuracore/zakura:[0-9a-zA-Z.\-]+
verified: 2026-12-09
source: crates/ths-cli/src/runtime/images.rs (ZAKURA_IMAGE)
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/crates/ths-cli/src/runtime/images.rs
extract: const ZAKURA_IMAGE: &str = "([^"]+)"
```

```facts
id: ths-rust-toolchain
value: 1.98.0
pattern: Rust 1\.[0-9]+\.[0-9]+|rust-toolchain[^;\n]*1\.[0-9]+\.[0-9]+
verified: 2026-10-02
source: rust-toolchain.toml
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/rust-toolchain.toml
extract: ^channel = "([^"]+)"
```

```facts
id: nu7-testnet-height
value: 4,465,026
pattern: 4,?465,?026|NU7[^\n]{0,40}Testnet[^\n]{0,40}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-09
source: ZIP 259
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0259.md
extract: ^ACTIVATION_HEIGHT \(NU7\)\n: Testnet: ([0-9]+)
```

```facts
id: nu7-mainnet-height
value: 3,543,405
pattern: 3,?543,?405|NU7[^\n]{0,40}Mainnet[^\n]{0,40}height[^\n]{0,4}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-09
source: ZIP 259 (Final); zcash/zips README.rst "Settled Mainnet Network Upgrade"
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0259.md
extract: ^ACTIVATION_HEIGHT \(NU7\)\n: Testnet: [0-9]+\n: Mainnet: ([0-9]+)
```

```facts
id: nu7-branch-id
value: 0x77190AD9
pattern: 0x77190AD9
verified: 2026-12-09
source: ZIP 259
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0259.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0x[0-9A-Fa-f]{8})
```

```facts
id: nu63-branch-id
value: 0x37A5165B
pattern: 0x37A5165B
verified: 2026-12-09
source: ZIP 258
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0258.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0x[0-9A-Fa-f]{8})
```

```facts
id: nu63-mainnet-height
value: 3,428,143
verified: 2026-12-09
source: ZIP 258
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0258.md
extract: ^ACTIVATION_HEIGHT \(NU6\.3\)\n: Testnet: [0-9]+\n: Mainnet: ([0-9]+)
```
```facts
id: nu8-zip280-status
value: Draft
verified: 2026-12-17
source: ZIP 280 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^\s*Status:\s*(\S+)
```
```facts
id: nu8-mainnet-height
value: 3,685,000
pattern: 3,?685,?000|NU8[^\n.;]{0,60}Mainnet[^\n.;]{0,60}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-17
source: ZIP 280 ACTIVATION_HEIGHT (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^ACTIVATION_HEIGHT \(NU8\)\n: Testnet: [^\n]*\n: Mainnet: ([^\n]*)
```
```facts
id: nu8-testnet-height
value: 4,726,000
pattern: 4,?726,?000|NU8[^\n.;]{0,60}Testnet[^\n.;]{0,60}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-17
source: ZIP 280 ACTIVATION_HEIGHT (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^ACTIVATION_HEIGHT \(NU8\)\n: Testnet: ([^\n]*)
```
```facts
id: nu8-branch-id
value: 0x42E13092
pattern: 0x42E13092
verified: 2026-12-17
source: ZIP 280 CONSENSUS_BRANCH_ID (Draft)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0[xX][0-9A-Fa-f]{8})
```
```facts
id: nu8-stale-preactivation
kind: forbid
negation: true
pattern: (?i)\bNU8\b(?=[^\n.;]{0,130}\b(?:no activation height|not scheduled|neither scheduled nor deployed)\b)|(?:zcash/zips(?:/pull/|#)(?:1518|1520|1521)|\bZIPs?\s*(?:273|274|333)\b(?=[^\n.;]{0,140}\b(?:are|exists? only as)\s+open pull requests\b))
verified: 2026-12-16
source: ZIP 280 assigns Testnet 4,726,000 and Mainnet 3,685,000; ZIPs 273, 274 and 333 are numbered Drafts in zcash/zips
```

```facts
id: nu8-stale-scheduled-mainnet
kind: forbid
negation: true
pattern: (?i)\bNU8\b(?=[^\n.;]{0,120}\bnot yet (?:active )?on Mainnet\b)|\bNU8\b[^\n.;]{0,80}\bnot yet active on Mainnet\b|Mainnet activation is scheduled|\bNU8\b[^\n.;]{0,60}\bnot yet\b[^\n.;]{0,30}\bMainnet\b
verified: 2026-12-17
source: NU8 activated on Mainnet at block 3,685,000 on 2026-12-17; present-tense claims that Mainnet activation is still pending are stale. Release-property statements using the past or a version scope, such as a release that schedules NU8 at a height, do not match
```

```facts
id: nu8-testnet-protocol-version
value: 170200
verified: 2026-12-17
source: ZIP 280 MIN_NETWORK_PROTOCOL_VERSION (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^MIN_NETWORK_PROTOCOL_VERSION \(NU8\)\n: Testnet: ([0-9]+)
```

```facts
id: nu8-mainnet-protocol-version
value: 170210
verified: 2026-12-17
source: ZIP 280 MIN_NETWORK_PROTOCOL_VERSION (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^MIN_NETWORK_PROTOCOL_VERSION \(NU8\)\n: Testnet: [0-9]+\n: Mainnet: ([0-9]+)
```

```facts
id: zip219-status
value: Draft
verified: 2026-12-17
source: ZIP 219 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0219.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip248-status
value: Draft
verified: 2026-12-17
source: ZIP 248 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0248.rst
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip248-v7-format
value: This ZIP proposes an encoding for v7 Zcash transactions
verified: 2026-12-16
source: ZIP 248 Abstract
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0248.rst
extract: (This ZIP proposes an encoding for v7 Zcash transactions)
```

```facts
id: zip248-v7-version-group
value: 0x8787A320
verified: 2026-12-16
source: ZIP 248 v7 transaction format definition
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0248.rst
extract: (0x[0-9A-Fa-f]{8})`` for v7 transactions
```

```facts
id: zip219-sapling-deposit-stop
value: No new value can enter the *Sapling pool* after activation, from any transaction version, including coinbase.
verified: 2026-12-16
source: ZIP 219 Requirements
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0219.md
extract: ^\* ((?:No new value can enter the \*Sapling pool\* after activation, from any)\n  transaction version, including coinbase\.)
```

```facts
id: zip317-statuses
value: [Revision 0] Active, [Revision 1: NU6.3] Active, [Revision 2] Proposed, [Revision 3: NU8] Draft
verified: 2026-12-17
source: ZIP 317 Status line in zip-0317.rst; the zcash/zips index inconsistently marks Revision 3 Proposed
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0317.rst
extract: ^\s*Status:\s*(.+)$
```

```facts
id: zip239-status
value: Final
verified: 2026-12-17
source: ZIP 239 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0239.rst
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip374-status
value: [Revision 0] Draft
verified: 2026-12-17
source: ZIP 374 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0374.md
extract: ^\s*Status:\s*(.+)$
```

```facts
id: zip273-status
value: Draft
verified: 2026-12-17
source: ZIP 273 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0273.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip274-status
value: Draft
verified: 2026-12-17
source: ZIP 274 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0274.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip333-status
value: Draft
verified: 2026-12-17
source: ZIP 333 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0333.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zakura-changelog-tip
value: 1.10.1
verified: 2026-12-17
source: zakura-core/zakura CHANGELOG first numbered release; GitHub marks v1.10.1 as a pre-release
upstream: https://raw.githubusercontent.com/zakura-core/zakura/main/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: zakura-zcashd-sidecar
value: zakuracore/zcashd:v1.4.0
verified: 2026-12-17
source: zakura-core/zakura docs/zcashd-compat.md at v1.10.0
upstream: https://raw.githubusercontent.com/zakura-core/zakura/v1.10.0/docs/zcashd-compat.md
extract: (zakuracore/zcashd:v[0-9]+\.[0-9]+\.[0-9]+)
```

```facts
id: zakura-zcashd-sidecar-prerelease
value: zakuracore/zcashd:v1.4.1
verified: 2026-12-17
source: zakura-core/zakura docs/zcashd-compat.md at v1.10.1
upstream: https://raw.githubusercontent.com/zakura-core/zakura/v1.10.1/docs/zcashd-compat.md
extract: (zakuracore/zcashd:v[0-9]+\.[0-9]+\.[0-9]+)
```

```facts
id: zebra-release
value: 8.0.1
verified: 2026-12-17
source: ZcashFoundation/zebra CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/ZcashFoundation/zebra/main/CHANGELOG.md
extract: ^## \[Zebra ([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: lightwalletd-release
value: 0.7.0
verified: 2026-12-17
source: zcash/lightwalletd CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/lightwalletd/master/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: zinder-release
value: 0.43.0
verified: 2026-12-17
source: ZcashFoundation/zinder CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/ZcashFoundation/zinder/main/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: zallet-release
value: 0.1.0-beta.5
verified: 2026-12-17
source: zcash/zallet CHANGELOG first numbered release; the beta suffix is part of the version while the line stays in beta
upstream: https://raw.githubusercontent.com/zcash/zallet/main/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+(?:-beta\.[0-9]+)?)\]
```

```facts
id: librustzcash-protocol-release
value: 0.12.1
verified: 2026-12-17
source: zcash/librustzcash zcash_protocol CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/components/zcash_protocol/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-primitives-release
value: 0.32.1
verified: 2026-12-17
source: zcash/librustzcash zcash_primitives CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/zcash_primitives/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-transparent-release
value: 0.13.1
verified: 2026-12-17
source: zcash/librustzcash zcash_transparent CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/zcash_transparent/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-address-release
value: 0.15.1
verified: 2026-12-17
source: zcash/librustzcash zcash_address CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/components/zcash_address/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-keys-release
value: 0.18.1
verified: 2026-12-17
source: zcash/librustzcash zcash_keys CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/zcash_keys/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-client-backend-release
value: 0.26.0
verified: 2026-12-17
source: zcash/librustzcash zcash_client_backend CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/zcash_client_backend/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-client-sqlite-release
value: 0.24.0
verified: 2026-12-17
source: zcash/librustzcash zcash_client_sqlite CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/zcash_client_sqlite/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: librustzcash-pczt-release
value: 0.11.0
verified: 2026-12-17
source: zcash/librustzcash pczt CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zcash/librustzcash/main/pczt/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: zakura-common-version
value: 7.0.0
pattern: (?i)zakura[^\n]{0,80}common[^\n]{0,120}7\.0\.0
verified: 2026-12-17
source: zakura-core/common workspace package version at the 7.0.0 release-prepare commit; the main branch later enters the 7.0.1 release-candidate cycle, so this oracle is pinned to the stable release
upstream: https://raw.githubusercontent.com/zakura-core/common/910a12672edf5c8610c78c5b166e32cf5b4adea5/Cargo.toml
extract: \[workspace\.package\]\nversion = "([^"]+)"
```

```facts
id: zakura-wallet-rc-version
value: 0.2.0-rc.8
pattern: (?i)zakura[^\n]{0,80}wallet(?: library|-libraries)[^\n]{0,140}0\.2\.0-rc\.[0-9]+
verified: 2026-12-17
source: zakura-core/wallet-libraries zakura-pczt package version; at verification zakura-client-backend, zakura-client-sqlite, and zakura-wallet-lib match it, while zakura-pq-keys is one release candidate behind at 0.2.0-rc.7
upstream: https://raw.githubusercontent.com/zakura-core/wallet-libraries/main/librustzcash/pczt/Cargo.toml
extract: ^version = "([^"]+)"
```

```facts
id: ths-workspace-version
value: 0.5.1
verified: 2026-12-17
source: Cargo.toml ([workspace.package])
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/Cargo.toml
extract: ^\[workspace\.package\]\n(?:.*\n)*?version = "([^"]+)"
```

```facts
id: address-faucet-idempotency
kind: forbid
pattern: faucet[^\n]{0,100}(?:no idempotency|(?:creates?|has|requires?|needs?|with) no activity row|does not (?:create|persist)[^\n]{0,30}(?:activity|row)|without (?:an? )?idempotency)|(?:no idempotency|no activity row)[^\n]{0,60}faucet
verified: 2026-10-16
source: crates/ths-server/src/api/payments.rs — production faucet_address requires the key and persists via db/address_faucet.rs::claim_address_faucet; payments/progression.rs resumes intent
```

```facts
id: nu63-tx-versions
kind: forbid
pattern: transactions are (?:all )?version 6|(?:all|only) transactions (?:are|use|must be) (?:v6|version 6)|v6[- ]only transactions|version 6 transactions only
verified: 2026-10-08
source: ZIPs 229/2003 — NU6.3 permits v4, v5, and v6; v6 is required for Ironwood outputs and v4 is disallowed only from NU7
```
```facts
id: nu63-orchard-receives
kind: forbid
negation: true
pattern: (?i)\b(?:new|incoming)\s+(?:shielded\s+)?(?:value|notes?|outputs?)\b[^\n.;:!]{0,30}\b(?:goes?|flows?|sent|moves?|moved|enters?|entered|to|into)\b[^\n.;:!]{0,15}\bOrchard\b|\bOrchard\b[^\n.;:!]{0,40}\b(?:receives?|accepts?|gets)\s+(?:new|incoming)\b
verified: 2026-10-12
source: ZIP 229/NU6.3 — new shielded value goes to Ironwood; Orchard is spend-only for new value post-NU6.3
```

```facts
id: zip317-consensus
kind: forbid
negation: true
pattern: (?i)\bZIPs? ?317\b[^\n]{0,50}\bconsensus\b|\bconsensus\b[^\n]{0,50}\bZIPs? ?317\b
verified: 2026-10-12
source: ZIP 317 — the proportional fee is a wallet convention, not a consensus validity rule
```

```facts
id: zip320-tex-fixture
value: t1VmmGiyjVNeCjxDZzg7vZmd99WyzVby9yC
pattern: t1VmmGiyjVNeCjxDZzg7vZmd99WyzVby9yC
verified: 2026-11-26
source: ZIP 320 reference implementation — transparent P2PKH fixture address (rst oracle coverage)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0320.rst
extract: bs58check\.decode\('([^']+)'\)
```

```facts
id: zcashjs-version
value: 2.0.1
pattern: npm `latest`[^\n]{0,80}(?:0\.1\.[0-9]+|1\.0\.0(?:-rc\.[0-9]+)?|2\.0\.[0-9]+)
verified: 2026-12-17
source: npm dist-tag latest (no allowed oracle host); 2.0.1 changelog and package manifests at commit 4610c63
```

```facts
id: zcashjs-node-engine
value: >=22.3.0
verified: 2026-12-17
source: package.json at commit 4610c63 for zcashjs 2.0.1
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/4610c63c6d56186a5374ac14d339256052b2c32d/package.json
extract: "node":\s*"([^"]+)"
```

```facts
id: zcashjs-node-security-floor
value: 22.23.4
verified: 2026-12-17
source: zcashjs 2.0.1 docs/api/platforms.md recommended Node security floor
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/platforms.md
extract: Node ([0-9]+\.[0-9]+\.[0-9]+)\+
```

```facts
id: zcashjs-mainnet-nu8-preset
value: Nu8: 3685000
verified: 2026-12-17
source: zcashjs 2.0.1 changelog built-in mainnet preset
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/4610c63c6d56186a5374ac14d339256052b2c32d/CHANGELOG.md
extract: built-in mainnet preset now carries `?(Nu8: 3685000)`?
```

```facts
id: zcashjs-protocol-crate
value: 0.10.6
pattern: (?i)bundled[^\n]{0,50}zcash_protocol.{0,5}[0-9]+\.[0-9]+\.[0-9]+
verified: 2026-12-17
source: docs/api/networks-amounts.md at commit 4610c63, preset activation maps match bundled zcash_protocol
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/networks-amounts.md
extract: zcash_protocol.{0,4}?([0-9]+\.[0-9]+\.[0-9]+)
```

```facts
id: sprout-migration-since
value: 2.0.5-2
pattern: since zcashd (?:\*\*)?[0-9]+\.[0-9]+\.[0-9]+-[0-9]+|zcashd ≥ ?[0-9]+\.[0-9]+\.[0-9]+-[0-9]+
verified: 2026-11-26
source: zcashd docs — "As of version 2.0.5-2 of zcashd" the tool is available
upstream: https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html
extract: As of version ([0-9.\-]+)
```

```facts
id: sprout-migration-interval
value: 500
pattern: [0-9]+[- ]block[- ]height interval
verified: 2026-11-26
source: zcashd docs — batches "whenever the blockchain reaches a 500 block height interval"
upstream: https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html
extract: ([0-9]+) block height interval
```

```facts
id: sprout-migration-batch-cap
value: 5
pattern: up to [0-9]+ transactions
verified: 2026-11-26
source: zcashd docs — "creating up to 5 transactions" per interval
upstream: https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html
extract: up to ([0-9]+) transactions
```
