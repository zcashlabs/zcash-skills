# NU8 and Bonsai reference

**NU8 is active on public Testnet from block 4,726,000. Mainnet activation is scheduled at block 3,685,000 in ZIP 280, which is still a Draft. Until Mainnet reaches that block, NU7 is the current Mainnet upgrade. Check the network and the current height before treating any NU8 rule as active.**

Verified on 2026-12-14 against Draft ZIPs 280, 248, 219, 273, 274, 333, related NU8 ZIPs, zcashjs v2.0.0, and node release notes. These ZIPs are still Drafts even though NU8 is active on public Testnet. Pin exact revisions before implementing byte-level behavior.

## ZIP map

| ZIP | Status on 2026-12-14 | What it changes or defines |
| --- | --- | --- |
| [ZIP 280](https://zips.z.cash/zip-0280) | Draft | NU8 deployment, branch ID `0x42E13092`, Testnet 4,726,000, scheduled Mainnet 3,685,000, protocol versions 170200/170210, active v7 bundle and sighash variants |
| [ZIP 248](https://zips.z.cash/zip-0248) | Draft | Extensible v7 transaction format, bundle registry, shared transparent outpoint space, v7 sighash and authorization structure |
| [ZIP 239](https://zips.z.cash/zip-0239) | Final; ZIP 248 specifies NU8 changes to it | wtxid relay terminology and rules extended so v5 and later transactions, including v7, use the existing mechanism without a new inv type or protocol version |
| [ZIP 219](https://zips.z.cash/zip-0219) | Draft | Stops new value entering Sapling from NU8; coinbase transactions may not contain Sapling outputs; existing Sapling funds remain spendable under its rules |
| [ZIP 2002](https://zips.z.cash/zip-2002) | Draft | Explicit transaction fee bundle type 5 in v7 |
| [ZIP 233](https://zips.z.cash/zip-0233) | Draft | Explicit NSM value-pool delta for removing funds from circulation as bundle type 6 |
| [ZIP 273](https://zips.z.cash/zip-0273) | Draft | Transparent post-quantum outputs and inputs, provisional Unified Address receiver typecode `0x04`, UIVK list, relay-policy guidance |
| [ZIP 274](https://zips.z.cash/zip-0274) | Draft | Bonsai stateless hash-based signatures, public-key and signature sizes, regular and high-volume signer profiles |
| [ZIP 333](https://zips.z.cash/zip-0333) | Draft | Post-quantum transparent key derivation, initial restrictions, windows, receiver issue, change, and watch-only export behavior |
| [ZIP 374](https://zips.z.cash/zip-0374) | Revision 0 Draft | PCZT versions, including PCZT v3 as the only version that can carry a v7 transaction with explicit fee, NSM amount, PQ inputs, and PQ outputs |
| [ZIP 316](https://zips.z.cash/zip-0316) | Revision 0 active; Revision 1 withdrawn; Revision 2 draft | Unified Address and viewing-key encoding framework used by the ZIP 273 receiver |
| [ZIP 317](https://zips.z.cash/zip-0317) | Revision 3 Proposed in the index but Draft in `zip-0317.rst` | NU8 weighted fee guidance for legacy transparent and PQ input bytes and PQ outputs; status is inconsistent upstream |

## Scope and security posture

Bonsai is a post-quantum transparent signature mechanism, not a shielded pool. ZIP 273 outputs and spends are visible on chain. ZIP 280 describes NU8 as immediate post-quantum mitigation and groundwork for a future post-quantum shielded pool; it does not by itself make Zcash categorically quantum-safe. ZIP 2005's quantum-recoverable Ironwood note plaintexts are already live from NU6.3, but that ZIP says it does not by itself make the protocol secure against quantum adversaries.

NU8 keeps v5 and v6 transactions valid and adds v7. In the NU8 epoch the active bundle pairs are transparent `(0, 0)`, coinbase `(1, 0)`, Sapling `(2, 0)`, Orchard `(3, 0)`, Ironwood `(4, 0)`, transaction fee `(5, 0)`, and ZIP 233 NSM `(6, 0)`. Sighash variant 0 is active for the Transparent, Sapling, Orchard, and Ironwood bundles.

## Outputs, inputs, and outpoints

A ZIP 273 format 0 output is 42 bytes:

| Field | Bytes | Meaning |
| --- | ---: | --- |
| value | 8 | zatoshi value |
| format | 1 | currently format 0 |
| scheme | 1 | scheme 1 is Bonsai |
| commitment | 32 | BLAKE2b-256 commitment to the script body |

ZIP 248 places legacy transparent and PQ outputs in one shared outpoint space, with legacy outputs first. A legacy input must spend a legacy coin and a PQ input must spend a PQ coin. The output index alone does not identify the coin kind; validation uses the referenced coin. As with legacy transparent coins, an outpoint must refer to an unspent coin and no coin may be spent twice.

A PQ output created by coinbase is subject to the same 100-block maturity boundary as a transparent coinbase output. ZIP 248 also carries forward the transparent-coinbase spend restriction: if a legacy transparent input or PQ input of a v7 transaction spends an output created by coinbase, both the legacy transparent and PQ output counts must be zero. Miner payout support therefore does not imply ordinary transparent change or transfer behavior from an immature or transparently respent coinbase output.

A Bonsai public key is 40 bytes. A Bonsai signature is exactly 7,812 bytes. A single-key input script is 7,858 bytes and ZIP 273 calculates the whole single-key input as 7,903 bytes. The same signature format is used by regular and high-volume signer profiles. Do not size transactions, memory, or relay policy with legacy P2PKH assumptions.

ZIP 273 relay policy is separate from consensus. It recommends a default maximum of 320,000 bytes for the complete serialized transaction, applying to all transactions including those with no PQ inputs, and 163 KiB (166,912 bytes) per PQ input script even though the consensus maximum is 174,080 bytes. Nodes should allow up to 20 signature operations per PQ input under this policy, and the ZIP applies the existing dust formula to a 42-byte PQ output as dust below 57 zatoshis. In the ZIP's non-normative worked shape of only 1-of-20 inputs, one P2PKH output, and no other bundles, each input contributes 8,724 bytes and the default limit permits at most 36 inputs; that bound depends on transaction shape and node configuration.

## Keys, derivation, and reuse

ZIP 274 defines Bonsai as a stateless hash-based signature scheme derived from SPHINCS+/SLH-DSA. The signing budget is not visible to verifiers and is not a hard cliff:

| Profile | Budget | Notes |
| --- | ---: | --- |
| regular | 2^21 signatures | intended for hardware wallets and phones |
| high-volume | 2^28 signatures | intended for exchanges, mining pools, and similar high-volume signers |

Count signatures across every copy of the key. A signer that could exceed the regular budget should use a high-volume key. A signer that could exceed the high-volume budget must count in durable shared storage and stop or move to a new key at the budget. Past the budget, security degrades gradually rather than causing immediate failure, but that is not permission to ignore accounting.

ZIP 333 derives keys through a ZIP 32 registered subtree. In path notation the draft gives:

```text
m_pq / 333' / coin_type' / account' / scope' / (index', tag)
```

The key origin contains network, account, scope, index, scheme, and mode. Coin type is 133 on Mainnet and 1 on Testnet/Regtest. All keys in one account use one mode. The wallet must record the mode; a restore uses regular mode unless the user states the account was high-volume. Recovery must use the original Bonsai revision.

The general draft parameters are settlement depth 100 blocks, external window width 10, and internal window width 5. The current initial restrictions override important parts of that design: internal-scope keys must not be derived, the external window width is 1, wallets are recommended to issue only external key index 0, and PQ change goes to the receiver of an already issued external key. If the transaction spends a PQ output, that key belongs to the account of an output it spends; otherwise it belongs to the account the transaction spends from. Treat these restrictions as current draft behavior, not as a permanent design.

The window exists because no party can derive a Bonsai public key from public data. A full wallet must not issue or reserve indices at or beyond the window end, must watch every index below it, and must recompute the window as settled payments are found during restore. It must store an issued-index record before showing that receiver. If every key below the window end is issued, the wallet should explain that a fresh receiver becomes available only after a payment settles.

## Unified Addresses and watch-only export

ZIP 273 provisionally assigns ZIP 316 receiver typecode `0x04` to post-quantum pay-to-script-hash format 0. It remains provisional while ZIP 273 is Draft. Receiver data is 33 bytes: scheme byte plus 32-byte commitment. A sender selecting it copies the scheme and commitment unchanged into the format 0 output.

Production rules in the current Draft:

- Use the Revision 2 `tu` Unified Address form.
- Include exactly one typecode `0x04` receiver if one is present.
- ZIP 273 permits one Orchard receiver at the same diversifier index; after NU6.3 a payment to that receiver lands in Ironwood. ZIP 333 additionally forbids a full wallet from including that Orchard receiver when it has been shown in another address, including when a pre-activation transaction paid it.
- Do not combine the PQ receiver with P2PKH, P2SH, or Sapling receivers.
- Sender preference is Orchard first, then the PQ receiver.

A Revision 2 UIVK may contain one typecode `0x04` item whose data is one or more concatenated 33-byte entries. It is not permitted in a UFVK under ZIP 273. Entry `j` maps to diversifier index `j`. A watch-only wallet watches every entry but cannot derive entries beyond the exported list. Re-exports must be append-only: changing an already known entry is invalid, while appended entries extend the watched set.

Privacy is weaker than shielded receivers. A party holding the PQ list can link its entries to one account. Everyone can link payments to a reused receiver. Server-assisted discovery also reveals watched receivers to that server. Under the initial restrictions, using only external key index 0 also links change back to the same receiver. Do not present a Bonsai address as a privacy-preserving shielded address.

## zcashjs v2 payment behavior

zcashjs v2.0.0 puts Bonsai and Ironwood payments through the same operation lifecycle. Explicit funding selects the route:

| Funding | Inputs | Permitted recipient |
| --- | --- | --- |
| omitted or `'policy'` | configured v6 transaction policy | ordinary addresses |
| `'ironwood'` | Ironwood notes | Bonsai only with `allowBonsaiRecipient: true` |
| `'bonsai'` | discovered Bonsai coins | Ironwood; Bonsai with `allowBonsaiRecipient`; legacy transparent with `allowTransparentRecipient` |

Important implementation behavior:

- PQ payments have one recipient and no memo.
- A Unified Address carrying expiry height or time is refused with `INVALID_ADDRESS` before coins are reserved.
- Missing recipient consent fails `INVALID_ARGUMENT` with detail `RECIPIENT_CONSENT_REQUIRED`.
- `funding: 'ironwood'` to an ordinary address fails `UNSUPPORTED_POOL` with detail `UNSUPPORTED_ROUTE`.
- An ordinary proposal to a Bonsai-only recipient can fail `BONSAI_SEND_REQUIRED`.
- The engine re-checks discovery and funding before submission against a light server index that must report `pqTransparentSupport`.
- Bonsai discovery is per-account and opt-in through `sync({ bonsai: { accounts, discovery: 'public' } })`.
- `wallet.bonsai.provision({ accountId, mnemonic, passphrase? })` derives keys requested by discovery without issuing an address. The documented restore order is sync, provision, sync, then `addresses.bonsai`.
- `getBalance({ accountId, bonsai: true })` reports a separate Bonsai value with coverage. It is never included in `amounts.total`; incomplete coverage is unknown, not zero.
- `getHistory({ accountId, bonsai: true })` reports Bonsai movements apart from ordinary `items` so the same value is not counted twice.
- zcashjs v2.0.0 documentation says one Bonsai input on the current engine costs at least 250,000 zatoshis. That is a versioned implementation observation, not a consensus constant.
- `wallet.addresses.bonsai({ ..., pqOnly: true })` can issue a Bonsai-only address. If `issued.reused` is true, the address is linkable to an earlier one; do not silently present it as fresh.

External signing uses a PCZT v3 export/import flow bound to the reviewed proposal. ZIP 374 Revision 0 is still a Draft; PCZT v3 is the only PCZT version that can carry a v7 transaction, and it can carry no other transaction version. It represents the NU8 transparent, Sapling, Orchard, Ironwood, fee, and ZIP 233 NSM bundles at variant 0, but not the coinbase bundle or any other bundle or sighash variant. A v3 PCZT can disclose PQ bodies and key origins before they are public, so handle it as sensitive data. A mismatched zcashjs request or reply fails `PCZT_ASSOCIATION_MISMATCH`. Export records exposure before returning bytes. Abandoning exported work requires `confirmNoExternalSignature: true`; signed work fails `ALREADY_SIGNED`. Broadcast sends the exact stored bytes through the operation journal.

## Fees and node policy

ZIP 317 remains wallet guidance, not consensus. Its Revision 3 publication state is inconsistent upstream on 2026-12-14: the zcash/zips index says Proposed while `zip-0317.rst` says Draft. The text applies to all transaction versions from NU8, raises the standard P2PKH input size to 160 bytes, and uses `ceiling((5T + P) / 800)` for v7 transparent inputs, where `T` is legacy transparent input bytes including `sighashInfo` and `P` is encoded PQ input bytes. Outputs count legacy transparent output bytes plus 42 bytes per PQ output. ZIP 273 calculates ten input actions for one 7,903-byte single-key input under that weighting.

Node implementations can differ. Zebra 8.0.0-rc.1 says its Revision 3 mempool and mining implementation counts a single-key post-quantum spend as 50 logical actions instead of 53. Zakura v1.10.0 says its mempool and mining policy counts one action per 800 post-quantum input bytes or 160 legacy transparent input bytes, and that a single-key Bonsai spend with one standard output requires 4,000 zatoshis instead of 20,000. Always identify whether a number came from ZIP guidance, a node relay floor, mining template selection, or a wallet engine.

## Acceptance matrix

| Layer | Evidence required before a support claim |
| --- | --- |
| Consensus | Network, height, branch ID, transaction version, active bundle pairs, sighash variant, and exact Draft ZIP revision |
| Node | Release notes showing NU8/v7 support, corrected authorization commitment, protocol version, state-format migration, mempool rules, RPC encoding, and support-end block |
| Light service | Exact release, indexed range, `pqTransparentSupport` or equivalent capability, transaction submission behavior, and compatibility with the selected node state format |
| SDK/wallet | Installed version, network parameter document, account mode and key provisioning, discovery coverage, proposal review, consent flags, operation journal, and recovery path |
| Signer | Key origin, profile, budget accounting across copies, seed/secret custody, PCZT association, and behavior after restart or loss |
| Chain evidence | Exact txid, block hash and height, input outpoints and coin kinds, output values/commitments, fee, confirmations, reorg handling, and post-scan wallet state |

Current release facts useful for that matrix, verified 2026-12-14:

- Zakura v1.10.0 schedules Mainnet NU8 at block 3,685,000, advertises protocol version 170210, uses Bonsai 0.4.0-rc.3, and supports paying a miner reward to a Bonsai receiver from NU8. Testnet nodes need v1.9.3 or newer for the corrected v7 authorization commitment.
- Zebra 8.0.0-rc.1 is a release candidate whose NU8 support is for public Testnet, not a final Mainnet release. It corrects the rc.0 v7 authorizing-data commitment and rejects trailing bytes in `sendrawtransaction` and lightwalletd `SendTransaction` with error `-22`. Its rc Mainnet support stops after block 3,680,355.
- zcashjs v2.0.0 has NU8 in its Testnet preset at block 4,726,000 but leaves `Nu8: null` in its Mainnet preset. Do not use that preset as evidence of Mainnet post-activation behavior.

## Operator checklist

Before calling a node, miner, indexer, or light service NU8-ready, record all applicable items:

1. Network and current height; whether the target is public Testnet, Mainnet, configured Testnet, or Regtest.
2. ZIP 280 branch ID `0x42E13092`, activation height, and minimum network protocol version for that network: 170200 on public Testnet and 170210 on Mainnet.
3. Exact node release and support-end height. Zakura v1.10.0 is the Mainnet release checked here; v1.9.3 is the Testnet correction floor. Zebra 8.0.0-rc.1 is a release candidate, with no final 8.0.0 present at verification.
4. State-format and wallet-format consequences. Zebra rc state v29 moves to v30 without a resync but without downgrade support; direct readers upgrade in coordination. Zakura v1.9.2's format 35 is a different database format and must not be conflated with Zebra v30. In the same release, PQ outputs moved from SHA-256 script commitments to the ZIP 273 BLAKE2b-256 commitment; every PQ address changed and old SHA-256 outputs cannot be spent, so fund only newly generated receivers from a compatible release pair.
5. Miner address and coinbase behavior. From NU8, the documented Zebra and Zakura block templates use v7 coinbase transactions and Sapling receivers cannot be paid. A v7 coinbase has no transparent input: its coinbase bundle carries the height, subsidy, lockbox deposits, and miner data, so integrations must not detect it only through `vin[0].coinbase`. Zakura v1.10.0 can pay a Bonsai receiver, while an Orchard receiver in the same address remains preferred for Ironwood unless policy rejects that pool. Zebra rc.0 instead refuses to start with a Sapling-only miner address or a Unified Address with no Orchard or transparent receiver; it pays an Orchard receiver into Ironwood, or otherwise a transparent receiver.
6. zcashd-compat sidecar version where used. Zakura v1.10.0 documentation pins zcashd v1.4.0 and says externally managed sidecars must upgrade before activation. Zebra rc.0 says its zcashd-compat sidecar does not support NU8 and stops following Testnet at activation.
7. Transaction parser, indexer, light-server, and submission behavior for v7, including direct database compatibility, `valuePoolDeltas`, `coinbase`, `pqvin`/`pqvout` or equivalent decoding, `pqTransparentSupport` or equivalent discovery capability, and trailing-byte rejection behavior.
8. Mempool and mining fee policy separately from ZIP 317 wallet guidance, because Zebra and Zakura release notes currently differ in their implementation details. Zebra rc.0 also says two ZIP 273 relay recommendations are not yet applied there: its mempool does not accept a PQ input spending an unmined PQ output, and it has no 320,000-byte transaction-size limit.

## Review before signing or broadcast

Record every item that can change funds or visibility:

1. Network, target height, branch/consensus context, expiry, and exact network parameter document.
2. Recipient address encoding, selected receiver, visibility, and whether recipient consent was explicit.
3. Funding route, selected notes or coins, input outpoints, recipient value, total fee, change receiver, and any unspent or incomplete discovery coverage.
4. Key origin, regular/high-volume mode, signatures already counted, remaining budget, and whether any copy of the key exists elsewhere.
5. Proposal id, review commitment, PCZT association, operation id, idempotency key, exact signed bytes, and prior submission attempts.
6. Node and service release/capability evidence, especially `pqTransparentSupport` for zcashjs Bonsai funding.
7. Post-broadcast oracle: exact txid, mempool or rejection evidence, mined block hash/height, confirmations, reorg behavior, rediscovered spend, and final ordinary plus Bonsai balances.

A successful HTTP call, a nonzero visible balance, or an address that merely contains a PQ receiver is not enough evidence.

## Sources

Last verified: 2026-12-14.

- [ZIP 273](https://zips.z.cash/zip-0273): PQ transparent outputs, shared outpoints, receiver typecode `0x04`, UIVK item, input sizes
- [ZIP 274](https://zips.z.cash/zip-0274): Bonsai keys, signatures, signer profiles, budgets, verification
- [ZIP 333](https://zips.z.cash/zip-0333): key derivation, initial restrictions, windows, receiver issue and watch-only export
- [ZIP 248](https://zips.z.cash/zip-0248) and [ZIP 280](https://zips.z.cash/zip-0280): v7 bundles, sighash variant, NU8 activation context
- [ZIP 317](https://zips.z.cash/zip-0317): Revision 3 weighted fee text and upstream status inconsistency
- [ZIP 374](https://zips.z.cash/zip-0374): PCZT v3 scope, v7-only rule, PQ body and key-origin sensitivity
- [zcashjs v2.0.0 send-shield](https://github.com/zcashlabs/zcashjs/blob/v2.0.0/docs/api/send-shield.md), [changelog](https://github.com/zcashlabs/zcashjs/blob/v2.0.0/CHANGELOG.md), and [networks](https://github.com/zcashlabs/zcashjs/blob/v2.0.0/docs/api/networks-amounts.md)
- [Zebra v8.0.0-rc.1](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0-rc.1) and [Zakura v1.10.0](https://github.com/zakura-core/zakura/releases/tag/v1.10.0) release notes
