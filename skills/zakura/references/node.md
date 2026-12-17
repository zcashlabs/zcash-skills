# Zakura node reference

Source: [zakura-core/zakura](https://github.com/zakura-core/zakura) (binary `zakurad`). Verify versions at use time — this page reflects the state observed when the skill was written.

## Install and run

| Path | Command / artifact |
| --- | --- |
| Interactive installer | `curl -fsSL https://zakura.com/install.sh \| bash` — can set up standard Zakura or a zcashd-compat variant |
| Docker | `zakuracore/zakura:<tag>`; compat sidecar image `zakuracore/zcashd:<tag>` |
| crates.io | `zakura` binary crate plus the `zakura-*` library family |
| Source | needs Rust, libclang, and a C++ compiler |

Basic mainnet Docker run:

```sh
docker run -d \
  --name zakura \
  -p 8233:8233 \
  -v zakurad-cache:/home/zakura/.cache/zakura \
  zakuracore/zakura:<tag>
```

`8233` is Mainnet P2P (`18233` on Testnet). The volume persists chain state across restarts. In Thus Spoke Zakura the Regtest node listens on loopback `18232` (RPC) / `18233` (P2P) via the pinned `zakuracore/zakura` image — see the `ths` skills.

## zcashd-compat mode

For operators (exchanges, custodians) whose integration depends on the `zcashd` wallet and RPC surface. Zakura is the consensus node facing the Zcash network; `zcashd` runs as a **P2P sidecar** making a single outbound connection to the local Zakura and listening to nothing else.

```text
Zcash network ═P2P (8233)═▶ zakurad ◀═P2P, internal only═ zcashd ◀─wallet RPC, ZMQ─ your systems
                            (front)   connect=zakura:8233  (sidecar)
```

zcashd config that produces this topology:

```text
connect=<zakura-host>:8233   # one outbound peer: Zakura
listen=0                    # no inbound P2P
```

| Provided by `zcashd` (unchanged) | Moved to Zakura |
| --- | --- |
| Wallet RPC methods (transparent + Sapling) | Public P2P networking and peer selection |
| Local block files, chainstate, indexes | Network-facing block and transaction relay |
| ZMQ notifications | Block templates for miners |
| Local RPC response semantics | DNS seeding and peer discovery |

Five installer modes under the zcashd-compat profile (`--install-profile zcashd-compat --mode <mode>`):

| Mode | Behavior |
| --- | --- |
| `split-binary` (default) | Installer drops `zakurad` + `zcashd`; operator runs both |
| `supervised` | Zakura downloads a hash-pinned `zcashd` and manages it (`[zcashd_compat].manage_zcashd = true`) |
| `docker-split-containers` | Two `docker run` commands |
| `docker-supervised` | One supervised container run |
| `build-from-source` | Validates source trees and toolchains; prints build and start commands |

The sidecar `zcashd` is a separate build with its own tags. In stable Zakura v1.10.0, `docs/zcashd-compat.md` says the embedded manifest pins the standalone Linux x86_64 sidecar from zcashd v1.4.0 by SHA-256, and split-container deployments use the matching `zakuracore/zcashd:v1.4.0` image. The v1.10.1 pre-release documentation moves that pin to zcashd v1.4.1 and the matching `zakuracore/zcashd:v1.4.1` image, and says settling a PQ transparent payment no longer requires unlocking the wallet to derive another key. Do not apply the pre-release pin to the stable release. Mainnet activation at block 3,685,000 has passed, so treat a Mainnet Zakura deployment or sidecar that missed the upgrade as already incompatible, and upgrade using the pin for the Zakura release being deployed. Public Testnet activation at block 4,726,000 has likewise passed, so treat a sidecar older than v1.4.0 as already disconnected. The v1.10.1 document says sidecars older than v1.4.0 lose their connection to Zakura at activation. An externally supplied `zcashd` binary must be updated separately.

Do not imply shielded/Ironwood-era wallet features exist on the sidecar — the sidecar's wallet RPC is the legacy transparent + Sapling surface.

## Release windows and NU8 readiness

Zakura v1.10.0 was released on 2026-12-14 and is the latest stable release at verification on 2026-12-17. Its changelog says it schedules NU8 on Mainnet at height 3,685,000, advertises network protocol version 170210, uses Common 7.0.0-rc.1 with Bonsai 0.4.0-rc.3 for post-quantum transparent signatures, and ends Mainnet support after block 3,728,739. It accepts a Unified Address with a Bonsai receiver as `mining.miner_address`; from NU8 its block templates and internal miner can pay the reward as a v7 post-quantum output, while an address that also has an Orchard receiver is still paid through Ironwood unless that pool is rejected by policy. Before NU8, an address that can only be paid through its post-quantum receiver cannot build a template. Zakura's release tooling and end-of-support code describe upgrade warnings as starting about three days before the halt, while enforcement follows block height rather than wall-clock time.

For public Testnet, v1.9.3 is the important correction floor: it changes the authorization commitment for v7 transactions spending transparent or post-quantum inputs. Nodes using the previous rule calculate a different block authorization root for blocks containing those spends. Do not characterize a pre-v1.9.3 Testnet node as following the corrected NU8 rules. The earlier v1.9.2 change is also wallet-critical: PQ outputs moved from SHA-256 script commitments to the ZIP 273 BLAKE2b-256 commitment, every PQ address changed, and outputs using the old SHA-256 commitment cannot be spent. Fund only newly generated receivers after checking the wallet and node release pair.

Zakura v1.10.1 was tagged as a pre-release on 2026-12-15, not a stable release. Its notes keep the same Mainnet support end at block 3,728,739, move the expensive parts of post-quantum transaction verification off async worker threads, and move the post-quantum verification dependencies from release candidates to Common 7.0.0, Zcash Script 0.0.4, and Bonsai 0.4.0. They also move the managed zcashd sidecar to v1.4.1. Check its release status and notes before recommending it.

Zakura v1.9.2 introduced database format 35 for the Future Dev and Legal Defense Fund lockbox. That format reuses the existing cache, but older Zakura versions cannot open it. The Zebra 8.0.x line moves correct-chain v29 state databases to v30 on first start without a resync and without downgrade support; direct database consumers such as Zaino and Zallet need coordinated upgrades. Do not conflate the two database formats or migration rules.

Zebra v8.0.1 is the latest release at verification on 2026-12-17, a drop-in upgrade over v8.0.0 that keeps the v30 database and makes peer reconnection more reliable. Both releases follow NU8 on Mainnet from block 3,685,000, advertise protocol version 170210, and end Mainnet support after block 3,777,123. The notes tell every Mainnet node to upgrade even when it runs rc.1, because both release candidates stop after block 3,680,355 and cannot follow NU8. Upgrading from 8.0.0, rc.0 or rc.1 preserves v30 state; upgrading from 7.x moves correct-chain v29 state to v30, while direct 6.x upgrades require a full resync. rc.1 fixed the v7 authorizing-data commitment bug from rc.0, and the 8.0.x line carries that correction; Testnet nodes that ran Zebra 7.x or rc.0 past activation may still need to delete Testnet state and resync if they finalized a fork block.

## Pruning and snapshots

- Native block pruning with configurable retention — a pruned Zakura is a full validating node but does not keep full historical blocks. Resolve the retention setting and the range available from the selected node before relying on historical RPCs.
- Snapshot bootstrapping trades trust: the skipped range is not independently verified by the node. Say so when recommending it.

## Historical benchmark claims

Treat the previously reported ~11 GB pruned snapshot and ~680× bootstrap speedup over P2P sync associated with [the snapshot page](https://zakura.com/snapshots) as historical claims requiring verification. They are not current measurements or defaults. Before quoting either, locate the dated source or archived revision, identify the Zakura version, chain height, snapshot format, pruning retention, hardware, network, and comparison workload, and verify what was timed or counted. If those conditions cannot be recovered, omit the number. For a current recommendation, measure the selected version and workload separately rather than carrying a historical ratio forward.

## P2P v2 (experimental)

A new transport stack (iroh/QUIC-based; see the `iroh`/`iroh-quinn` forks under `zakura-core`) targeting sub-500 ms worst-case block propagation, mempool aggregation for Project Tachyon, and bandwidth-bound sync. Off by default on Mainnet; documented DoS risks; not production-hardened. Do not enable it for someone else's node without flagging the maturity.

## Crate map

Node crates mirror the `zebra_*` layout (`zakura-chain`, `zakura-state`, `zakura-consensus`, `zakura-network`, `zakura-rpc`, `zakura-script`, `zakura-node-services`, `zakura-header-chain`, `zakura-mmr-tree`, `zakura-test`, `zakura-utils`, `zakura-jsonl-trace`, plus the publish-only `zakura-assets` crate excluded from the workspace). Wallet/crypto crates live separately:

- `zakura-core/common`: key, proof, protocol, transaction, and address crates including `zakura-keys`, `zakura-primitives`, `zakura-proofs`, `zakura-orchard`, `zakura-sapling-crypto`, `zakura-transparent`, `zakura-zip321`, `zakura-protocol`, and `zakura-address`
- `zakura-core/wallet-libraries`: `zakura-client-backend`, `zakura-client-sqlite`, `zakura-pczt`, `zakura-pq-keys`, and `zakura-wallet-lib` (the `zcash_client_*` wallet-layer crates forked onto the Zakura crypto stack), plus PIR and one-time-IVK support packages
- `zakura-core/ironwood-formal-verification` — Lean formal verification of the Ironwood pool
- `zakura-core/librustzcash` — fork of the upstream Rust assets

Downstream projects pin exact versions and may alias packages (e.g. `zcash_keys = { package = "zakura-keys", ... }`). Always read the consumer's `Cargo.toml`/`Cargo.lock` rather than assuming crate names.

## Useful docs in-repo

`docs/` holds `zcashd-compat.md`, `design/`, `specs/`, `decisions/`, `upstream-sync/`, `verify.md`, `security.md`, `cpu-profiling.md`, and release/runbooks (`pr-node-do-setup.md`, `security-hotfix-release.md`, `header-chain-v1.4-migration.md`). Prefer the doc at the checked-out revision over this summary.

## Sources

Last verified: 2026-12-17 (install modes, sidecar tags, release support windows, NU8 readiness).

- `zakura-core/zakura` `README.md` (installer, Docker run, crates.io install)
- `zakura-core/zakura` `docs/zcashd-compat.md` at v1.10.0 and v1.10.1 (stable and pre-release sidecar pins and NU8 upgrade warning)
- [Zakura v1.10.0 release notes](https://github.com/zakura-core/zakura/releases/tag/v1.10.0) (Mainnet NU8 height, protocol version, support window) and [v1.10.1 pre-release notes](https://github.com/zakura-core/zakura/releases/tag/v1.10.1) (dependency, verification-thread, and sidecar updates), [v1.9.3](https://github.com/zakura-core/zakura/releases/tag/v1.9.3) (v7 authorization correction), [v1.9.0](https://github.com/zakura-core/zakura/releases/tag/v1.9.0) (mandatory Mainnet halt), and the [release-notes README](https://github.com/zakura-core/zakura/blob/main/.github/release-notes/README.md) (warning lead)
- [Zebra v8.0.0 release notes](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0) (Mainnet NU8 release, state migration, support-end block) and [v8.0.0-rc.1 release notes](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0-rc.1) (Testnet NU8 correction history)
- [zakura-core/common](https://github.com/zakura-core/common) and [zakura-core/wallet-libraries](https://github.com/zakura-core/wallet-libraries) package manifests (crate ownership and release-candidate versions)
