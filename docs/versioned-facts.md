# Versioned facts

Single source of truth for version- and date-sensitive claims used by the
skills. When upstream changes one of these, update the value **and** the
`verified` date here, then run `python3 docs/check-facts.py` to find skill text
that disagrees. `pattern` is a Python regex — the checker flags any repo `.md`
file whose match text differs from `value`.

## Protocol / network upgrades

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Most recent settled Mainnet upgrade | NU7 (activated at height 3,543,405 on 2026-11-06 02:34 UTC) | 2026-12-14 | [zcash/zips README.rst](https://github.com/zcash/zips/blob/main/README.rst) "Settled Mainnet Network Upgrade", [ZIP 259](https://zips.z.cash/zip-0259) |
| NU7 status | Final; activation heights Testnet 4,465,026, Mainnet 3,543,405; `NSM_REISSUANCE_HEIGHT` Testnet 7,305,222, Mainnet 8,939,664 | 2026-12-14 | [ZIP 259](https://zips.z.cash/zip-0259) |
| NU8 status | Active on public Testnet from block 4,726,000; Mainnet activation scheduled at block 3,685,000 but not yet active. ZIP 280 (Deployment of the NU8 Network Upgrade) is Draft, created 2026-12-04; consensus branch ID `0x42E13092`; min network protocol version Testnet `170200` / Mainnet `170210`; v7 transactions (ZIP 248, Draft) added, v5 and v6 stay valid | 2026-12-14 | [ZIP 280](https://zips.z.cash/zip-0280) |
| NU8 contents | ZIP 219 (no new value into Sapling), ZIP 248 (v7 format), ZIP 233, ZIP 2002, ZIP 1018, and an update to the Final ZIP 239 relay rules. Post-quantum transparent ZIPs 273, 274 and 333 are numbered Draft ZIPs in the zcash/zips index; they are no longer merely open pull requests | 2026-12-14 | [ZIP 280](https://zips.z.cash/zip-0280), [ZIP 219](https://zips.z.cash/zip-0219), [ZIP 273](https://zips.z.cash/zip-0273), [ZIP 274](https://zips.z.cash/zip-0274), [ZIP 333](https://zips.z.cash/zip-0333) |
| NU8 support ZIP statuses | ZIPs 219, 248, 273, 274, 333, 233, 2002, and 1018 are Draft; ZIP 239 is Final; ZIP 374 is Revision 0 Draft | 2026-12-14 | [zcash/zips files](https://github.com/zcash/zips/tree/main/zips) |
| Ironwood quantum recoverability | ZIP 2005 Final; live with the Ironwood pool since NU6.3; does not by itself make Zcash quantum secure | 2026-12-14 | [ZIP 2005](https://zips.z.cash/zip-2005) |
| ZIP 223 (20-second blocks) | Draft; block spacing stays 25 s (ZIP 218) | 2026-12-14 | [ZIP 223](https://zips.z.cash/zip-0223) |
| NU7 transaction versions / Sprout | v4 invalid from NU7, v5 and v6 valid; Sprout funds unspendable (not burned; "may never be re-enabled") | 2026-12-14 | [ZIP 2003](https://zips.z.cash/zip-2003), ZIP 259 |
| NU7 consensus branch ID | `0x77190AD9` | 2026-12-14 | ZIP 259 |
| NU7 min network protocol version | Testnet `170180` / Mainnet `170190` | 2026-12-14 | ZIP 259 |
| NU7 block spacing / shielded action limits | 25 s; global 330, Orchard 330, Ironwood 330, Sapling 300 I/O, Sprout 0 | 2026-12-14 | [ZIP 218](https://zips.z.cash/zip-0218) (Final) |
| NU7 default expiry delta guidance | 120 blocks (was 40; about 50 minutes wall-clock), non-consensus | 2026-12-14 | ZIP 218 |
| NU6.3 activation heights | Mainnet 3,428,143; Testnet 4,134,000 | 2026-12-14 | ZIP 258 (Final) |
| NU6.3 consensus branch ID | `0x37A5165B` | 2026-12-14 | ZIP 258 |
| NU6.3 min network protocol version | `170160` (both networks; last shared value because ZIP 204 requires distinct values from NU7) | 2026-12-14 | ZIP 258 |
| ZIP 316 (Unified Addresses) | Revision 0 active; Revision 1 withdrawn; Revision 2 draft; 2026-12-10 clarification covers mixed-case rejection, all-uppercase handling, final padding bits, and lowercase HRP padding | 2026-12-14 | [ZIP 316](https://zips.z.cash/zip-0316) |
| ZIP 317 (conventional fee) | Rev 0 active; Rev 1 (Ironwood contribution) active, enacted at NU6.3; Rev 2 Proposed (`marginal_fee` 1,000, `weight_ratio_cap` 10). Rev 3 applies from NU8; the zcash/zips index marks it Proposed while `zip-0317.rst` marks it Draft, an upstream inconsistency verified on this date | 2026-12-14 | [ZIP 317](https://zips.z.cash/zip-0317) |
| ZIP 374 (PCZT) | Revision 0 Draft; PCZT v3 is the only PCZT version that can carry a v7 transaction, and it carries no other transaction version | 2026-12-14 | [ZIP 374](https://zips.z.cash/zip-0374) |
| ZIP 239 relay update | ZIP 239 remains Final; ZIP 248 specifies changes to its terminology and relay rules so v5 and later transactions, including v7, use `MSG_WTX` without a new inv type or peer protocol version | 2026-12-14 | [ZIP 239](https://zips.z.cash/zip-0239), [ZIP 248](https://zips.z.cash/zip-0248) |
| ZIP 320 (TEX addresses) | Active; `tex`/`textest` HRP, Bech32m P2PKH re-encode | 2026-12-14 | [ZIP 320](https://zips.z.cash/zip-0320) |
| ZIP 321 (payment URIs) | Active | 2026-12-14 | [ZIP 321](https://zips.z.cash/zip-0321) |

## Node and wallet software

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Zakura current release | v1.10.0 (2026-12-14); schedules Mainnet NU8 at block 3,685,000, advertises protocol 170210, support ends after block 3,728,739 | 2026-12-14 | [Zakura v1.10.0](https://github.com/zakura-core/zakura/releases/tag/v1.10.0) |
| Zakura Testnet NU8 correction floor | v1.9.3 or newer; it carries the corrected v7 transparent authorization commitment | 2026-12-14 | [Zakura v1.9.3](https://github.com/zakura-core/zakura/releases/tag/v1.9.3) |
| Zebra latest non-candidate release | v7.3.0 (2026-12-07); Mainnet support stops after block 3,676,768 | 2026-12-14 | [Zebra v7.3.0](https://github.com/ZcashFoundation/zebra/releases/tag/v7.3.0) |
| Zebra NU8 release candidate | v8.0.0-rc.1 (2026-12-11); its NU8 support is for public Testnet, no final 8.0.0 existed at verification, and rc Mainnet support stops after block 3,680,355 | 2026-12-14 | [Zebra v8.0.0-rc.1](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0-rc.1) |
| Zebra rc state migration | v29 state moves to v30 on first start without resync; downgrade unsupported; direct database consumers upgrade together | 2026-12-14 | [Zebra v8.0.0-rc.0](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0-rc.0) |
| Zakura zcashd-compat sidecar | zcashd v1.4.0; split-container image `zakuracore/zcashd:v1.4.0`; externally managed sidecars must upgrade before NU8 | 2026-12-14 | `zakura` repo `docs/zcashd-compat.md` at v1.10.0 |

## Thus Spoke Zakura (`zcashlabs/thus-spoke-zakura`)

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Workspace version | `0.5.0` | 2026-11-26 | `Cargo.toml` |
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
| Package | `@zcashlabs/zcash.js` npm `latest` `2.0.0`; npm `next` remains the older `1.0.0-rc.1`; no `0.1.4` was published | 2026-12-14 | npm dist-tags, GitHub release v2.0.0 |
| Node engine | `>=22.3.0` in v2.0.0 `package.json`; platform docs recommend Node `22.23.4+`, `24.22.1+`, or `26.12.1+`, with older Node 22.3+ warning | 2026-12-14 | `package.json` `engines`, `docs/api/platforms.md` |
| Bundled consensus and presets | `zcash_protocol` `0.10.6` through NU6.3; v2.0.0 presets are version-3 documents with NU7 at Mainnet 3543405 and Testnet 4465026 plus NU8 at Testnet 4726000; the v2.0.0 Mainnet preset still has `Nu8: null` | 2026-12-14 | `docs/api/networks-amounts.md` |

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
verified: 2026-12-14
source: ZIP 280 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^\s*Status:\s*(\S+)
```
```facts
id: nu8-mainnet-height
value: 3,685,000
pattern: 3,?685,?000|NU8[^\n.;]{0,60}Mainnet[^\n.;]{0,60}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-14
source: ZIP 280 ACTIVATION_HEIGHT (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^ACTIVATION_HEIGHT \(NU8\)\n: Testnet: [^\n]*\n: Mainnet: ([^\n]*)
```
```facts
id: nu8-testnet-height
value: 4,726,000
pattern: 4,?726,?000|NU8[^\n.;]{0,60}Testnet[^\n.;]{0,60}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-14
source: ZIP 280 ACTIVATION_HEIGHT (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^ACTIVATION_HEIGHT \(NU8\)\n: Testnet: ([^\n]*)
```
```facts
id: nu8-branch-id
value: 0x42E13092
pattern: 0x42E13092
verified: 2026-12-14
source: ZIP 280 CONSENSUS_BRANCH_ID (Draft)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0[xX][0-9A-Fa-f]{8})
```
```facts
id: nu8-stale-preactivation
kind: forbid
negation: true
pattern: (?i)\bNU8\b(?=[^\n.;]{0,130}\b(?:no activation height|not scheduled|neither scheduled nor deployed)\b)|(?:zcash/zips(?:/pull/|#)(?:1518|1520|1521)|\bZIPs?\s*(?:273|274|333)\b(?=[^\n.;]{0,140}\b(?:are|exists? only as)\s+open pull requests\b))
verified: 2026-12-14
source: ZIP 280 assigns Testnet 4,726,000 and Mainnet 3,685,000; ZIPs 273, 274 and 333 are numbered Drafts in zcash/zips
```

```facts
id: nu8-testnet-protocol-version
value: 170200
verified: 2026-12-14
source: ZIP 280 MIN_NETWORK_PROTOCOL_VERSION (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^MIN_NETWORK_PROTOCOL_VERSION \(NU8\)\n: Testnet: ([0-9]+)
```

```facts
id: nu8-mainnet-protocol-version
value: 170210
verified: 2026-12-14
source: ZIP 280 MIN_NETWORK_PROTOCOL_VERSION (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^MIN_NETWORK_PROTOCOL_VERSION \(NU8\)\n: Testnet: [0-9]+\n: Mainnet: ([0-9]+)
```

```facts
id: zip219-status
value: Draft
verified: 2026-12-14
source: ZIP 219 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0219.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip248-status
value: Draft
verified: 2026-12-14
source: ZIP 248 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0248.rst
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip248-v7-format
value: This ZIP proposes an encoding for v7 Zcash transactions
verified: 2026-12-14
source: ZIP 248 Abstract
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0248.rst
extract: (This ZIP proposes an encoding for v7 Zcash transactions)
```

```facts
id: zip248-v7-version-group
value: 0x8787A320
verified: 2026-12-14
source: ZIP 248 v7 transaction format definition
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0248.rst
extract: (0x[0-9A-Fa-f]{8})`` for v7 transactions
```

```facts
id: zip219-sapling-deposit-stop
value: No new value can enter the *Sapling pool* after activation, from any transaction version, including coinbase.
verified: 2026-12-14
source: ZIP 219 Requirements
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0219.md
extract: ^\* ((?:No new value can enter the \*Sapling pool\* after activation, from any)\n  transaction version, including coinbase\.)
```

```facts
id: zip317-statuses
value: [Revision 0] Active, [Revision 1: NU6.3] Active, [Revision 2] Proposed, [Revision 3: NU8] Draft
verified: 2026-12-14
source: ZIP 317 Status line in zip-0317.rst; the zcash/zips index inconsistently marks Revision 3 Proposed
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0317.rst
extract: ^\s*Status:\s*(.+)$
```

```facts
id: zip239-status
value: Final
verified: 2026-12-14
source: ZIP 239 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0239.rst
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip374-status
value: [Revision 0] Draft
verified: 2026-12-14
source: ZIP 374 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0374.md
extract: ^\s*Status:\s*(.+)$
```

```facts
id: zip273-status
value: Draft
verified: 2026-12-14
source: ZIP 273 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0273.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip274-status
value: Draft
verified: 2026-12-14
source: ZIP 274 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0274.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zip333-status
value: Draft
verified: 2026-12-14
source: ZIP 333 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0333.md
extract: ^\s*Status:\s*(\S+)
```

```facts
id: zakura-release
value: 1.10.0
verified: 2026-12-14
source: zakura-core/zakura CHANGELOG first numbered release
upstream: https://raw.githubusercontent.com/zakura-core/zakura/main/CHANGELOG.md
extract: ^## \[([0-9]+\.[0-9]+\.[0-9]+)\]
```

```facts
id: zakura-zcashd-sidecar
value: zakuracore/zcashd:v1.4.0
pattern: zakuracore/zcashd:v[0-9]+\.[0-9]+\.[0-9]+
verified: 2026-12-14
source: zakura-core/zakura docs/zcashd-compat.md at v1.10.0
upstream: https://raw.githubusercontent.com/zakura-core/zakura/v1.10.0/docs/zcashd-compat.md
extract: (zakuracore/zcashd:v[0-9]+\.[0-9]+\.[0-9]+)
```

```facts
id: ths-workspace-version
value: 0.5.0
verified: 2026-12-09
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
value: 2.0.0
pattern: zcashjs.{0,5}v?(?:0\.1\.[0-9]+|1\.0\.0(?:-rc\.[0-9]+)?|2\.0\.[0-9]+)
verified: 2026-12-14
source: npm dist-tag latest (no allowed oracle host); GitHub release v2.0.0
```

```facts
id: zcashjs-node-engine
value: >=22.3.0
verified: 2026-12-14
source: package.json at tag v2.0.0
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/v2.0.0/package.json
extract: "node":\s*"([^"]+)"
```

```facts
id: zcashjs-node-security-floor
value: 22.23.4
verified: 2026-12-14
source: zcashjs v2.0.0 docs/api/platforms.md recommended Node security floor
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/v2.0.0/docs/api/platforms.md
extract: Node ([0-9]+\.[0-9]+\.[0-9]+)\+
```

```facts
id: zcashjs-mainnet-nu8-preset
value: Nu8: null
verified: 2026-12-14
source: zcashjs v2.0.0 docs/api/networks-amounts.md mainnet preset
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/v2.0.0/docs/api/networks-amounts.md
extract: mainnet preset sets `?(Nu8: null)`?
```

```facts
id: zcashjs-protocol-crate
value: 0.10.6
pattern: zcash_protocol.{0,5}[0-9]+\.[0-9]+\.[0-9]+
verified: 2026-12-14
source: docs/api/networks-amounts.md at v2.0.0, preset activation maps match bundled zcash_protocol
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/v2.0.0/docs/api/networks-amounts.md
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
