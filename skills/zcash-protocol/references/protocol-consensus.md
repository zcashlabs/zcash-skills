# Protocol and consensus

## Choose the governing rule

Start with the [Zcash Protocol Specification and ZIP index](https://zips.z.cash/). Record the target network, activation heights, block height, transaction version, and the exact specification and ZIP revisions that apply. A ZIP page can contain an active revision plus drafts for future upgrades; current web text is not automatically the rule for an older height or pinned node.

| Layer | Example question | Authority |
| --- | --- | --- |
| Consensus | Would a block containing this transaction be valid at height `H`? | Activated protocol rule and applicable ZIP |
| Node policy | Will this node admit or relay the transaction now? | Selected node version and configuration |
| Wallet policy | What fee, receiver, or input selection does the wallet produce? | Applicable wallet standard and pinned library |
| Application | What status does the user see and when? | Product contract and observed wallet/chain state |

**Two boundary examples:** [ZIP 203](https://zips.z.cash/zip-0203) makes an ordinary transaction with nonzero expiry `N` invalid for inclusion after `N`; `N` itself remains eligible. [ZIP 317](https://zips.z.cash/zip-0317) describes a conventional fee and explicitly does not make its formula a consensus requirement. These belong to different layers even when the same transaction is involved.

### Worked classification

A wallet proposes fee `F`, the node rejects the transaction from its mempool, and a developer asks whether the transaction is “invalid.” Split the observation:

1. Check encoding, signatures/proofs, expiry, and active upgrade at the intended block height against the protocol rule. This answers block validity.
2. Check the selected node's mempool policy and rejection reason. This answers admission or relay behavior for that node version.
3. Check the wallet's fee strategy against the applicable ZIP 317 revision and implementation. This answers whether its construction follows the intended convention.

The same transaction can pass the consensus test and fail the mempool-policy test. A green wallet construction test establishes neither. Keep the exact rejection code, transaction bytes or txid, target height, and node version in the report.

## NU6.3 and the Ironwood pool

NU6.3 ([ZIP 258](https://zips.z.cash/zip-0258)) introduced the Ironwood shielded pool — an Orchard-*protocol* pool with its own note commitment tree, nullifier set, anchors, and chain value pool balance — and sealed the legacy Orchard pool. Governing documents: [ZIP 229](https://zips.z.cash/zip-0229) (version 6 transaction format, txid/sighash/block-commitment changes), [ZIP 2005](https://zips.z.cash/zip-2005) (quantum-recoverable note plaintexts, lead byte `0x03`), the updated Orchard Action circuit (consensus branch 6 verifying key), and the [Ironwood book](https://zcash.github.io/ironwood/) for design intent.

Key consensus consequences to test:

- No new value may enter the Orchard pool: `v^OrchardPoolBalance ≥ 0` per transaction after NU6.3, regardless of transaction version.
- Orchard-pool Actions must have `enableCrossAddress = 0` — an Orchard spend can produce change to the spender's own receiver but cannot pay a *different* Orchard-pool recipient.
- Coinbase must not contain Orchard-pool Actions.
- ZIP 209 turnstile tracking is extended to the Ironwood pool; `valuePools` reporting gains an `ironwood` entry — a real compatibility break for consumers with a fixed pool list (it broke pinned Zaino releases against Zebra 6).
- v6 transactions add the Ironwood-pool bundle (encoded as a second Orchard-shaped bundle); NU6.3 admits v4, v5, and v6 (v4 is only disallowed from NU7 onward), but only v6 can carry Ironwood outputs. Address encodings are unchanged — Ironwood notes sit at Orchard-protocol receivers.

Do not extrapolate pre-NU6.3 Orchard rules to current height, and do not treat "Orchard" in a UA as naming a distinct destination pool from Ironwood.

## NU7 ([ZIP 259](https://zips.z.cash/zip-0259))

ZIP 259 is Final. NU7 activated on Testnet at height 4,465,026 (2026-10-06) and on Mainnet at height 3,543,405 on 2026-11-06 at 02:34 UTC, and is the settled Mainnet upgrade per the [ZIPs README](https://github.com/zcash/zips/blob/main/README.rst). Consensus branch ID `0x77190AD9`; minimum network protocol versions 170180 (Testnet) / 170190 (Mainnet). NU7 deploys **no new transaction format** — v5 and v6 stay structurally valid — but every signature commits to a consensus branch ID, so a transaction signed before activation is invalid after it even though its format is unchanged. Verify these constants against the ZIP at use time.

Deployed changes:

- **ZIP 218** — block target spacing 75 s → 25 s. Per-block shielded limits: `GlobalShieldedBudget = 330` units across all shielded pools (an Orchard or Ironwood Action, a Sapling spend, and a Sapling output each cost 1; a Sprout JoinSplit costs 2), per-pool caps of 330 Orchard and 330 Ironwood actions, `SaplingBlockIOLimit = 300` spends+outputs, `SproutBlockJoinSplitLimit = 0`. Testnet minimum-difficulty threshold moves from 6 to 18 block spacings (block time > 450 s after parent). Block subsidies rescale so halvings are preserved.
- **ZIP 2003** — version 4 transactions invalid → Sprout funds became unspendable, since Sprout transfers exist only in v4. The v4 ban covers transparent-only and Sapling v4 transactions too. ZIP 2003 does not burn or unissue Sprout funds and says spending them may never be re-enabled; for holders, load [sprout-rescue](../../sprout-rescue/SKILL.md).
- **ZIP 235** — 60% of transaction fees removed from circulation (block-level consensus calculation, not a tx field).
- **ZIP 237** — halving-preserving Network Sustainability Mechanism; `NSM_REISSUANCE_HEIGHT` Testnet 7,305,222, Mainnet 8,939,664.
- **ZIP 207 rev 2 / ZIP 214 rev 3 / ZIP 2008** — funding-stream address periods, end heights (NU7 activation heights must be multiples of 3), and the `FS_FPF_ZCG_H3` address list.

**Expiry under NU7.** ZIP 203 expiry heights are still block heights, but wall-clock expiry is now 3× faster at the same delta. [ZIP 218](https://zips.z.cash/zip-0218) says a wallet SHOULD use a default expiry of 120 blocks after the target height from NU7 activation, up from 40 (~50 min at 75 s), to keep the same wall-clock expiry; a user-configured delta is kept as is. This is non-consensus default behavior — wallets and nodes that hard-code 40 now expire in ~17 minutes. Mempool eviction bounds measured in blocks compress the same way. Check what the pinned node/wallet actually defaults to, and note the boundary case: a transaction signed before NU7 activation is invalid after it regardless of its expiry height, because signatures commit to the branch ID.

**Rehearsing NU7 on Regtest.** Mainnet and Testnet are already past the boundary, so Regtest is where to exercise it. Run a Zakura (or Zebra) Regtest with NU7 assigned a deferred activation height — in the node config's `[network]` section, `testnet_parameters.activation_heights` is keyed by upgrade name (THS's generated `zakurad.toml` shows the pattern: `[network.testnet_parameters.activation_heights]` with `"NU6.3" = 1` etc.). That legacy key is still accepted on current Zebra/Zakura; the newer spelling is `network = { params = { activation_heights = { NU7 = H } } }` inside `[network]`. Mine up to `H-1`, build transactions under the old rules, cross `H`, then exercise: v4 rejection, pre-signed v5/v6 txs failing on branch ID, the new spacing under `generate`/`pow` behavior if the regtest controls difficulty, and expiry deltas in your wallet layer. In THS specifically the wallet's `regtest_network()` must mirror the node's activation heights (`nu7: Some(H)`; THS v0.5.0 takes `H` from `ths start --nu7-height`) or wallet and node disagree about which rules apply — keep both sides in sync, that's a real failure mode, not a hypothetical.

## NU8 and post-quantum work

Verified against the zcash/zips sources on 2026-12-17: **NU8 is active on public Testnet from block 4,726,000 and on Mainnet from block 3,685,000.** [ZIP 280](https://zips.z.cash/zip-0280), "Deployment of the NU8 Network Upgrade", is still a Draft created on 2026-12-04. It sets Testnet activation at block 4,726,000 and Mainnet activation at block 3,685,000. Do not call NU8 settled or Final: the [ZIPs README](https://github.com/zcash/zips/blob/main/README.rst) still names NU7, activated on Mainnet at height 3,543,405, as the most recent settled Mainnet upgrade. Re-read ZIP 280 before relying on a boundary, because a Draft can still be revised.

ZIP 280 gives consensus branch ID `0x42E13092` and minimum network protocol versions 170200 on Testnet and 170210 on Mainnet. It describes NU8 as limited to immediate post-quantum mitigations, disabling new value into Sapling, and laying groundwork for a post-quantum shielded pool.

### v7 transactions in NU8

[ZIP 248](https://zips.z.cash/zip-0248) defines the extensible v7 transaction format. NU8 does not remove v5 or v6: nodes must accept v5, v6, and v7 transactions when their other consensus rules permit them. In the NU8 consensus epoch, ZIP 280 activates these v7 `(bundleType, bundleVariant)` pairs: transparent `(0, 0)`, coinbase `(1, 0)`, Sapling `(2, 0)`, Orchard `(3, 0)`, Ironwood `(4, 0)`, transaction fee `(5, 0)`, and the ZIP 233 NSM field `(6, 0)`. A v7 transaction containing any other pair is invalid in that epoch. Sighash variant 0 is active for the Transparent, Sapling, Orchard, and Ironwood bundles; any other sighash variant is invalid there. A v7 Sapling bundle entry must contain at least one Sapling Spend or Output description; if both `nSpendsSapling` and `nOutputsSapling` would be zero, the bundle must be omitted instead.

[ZIP 2002](https://zips.z.cash/zip-2002) makes the transaction fee explicit in v7 through bundle type 5 variant 0, which has no effecting or authorizing data. For a non-coinbase v7 transaction, that value-pool entry is nonpositive and its absolute value is the fee; a coinbase v7 transaction uses the nonnegative entry for the gross total fees collected from other transactions in the block. v5 and v6 retain their existing fee representation. [ZIP 233](https://zips.z.cash/zip-0233) carries the explicit NSM value-pool delta for removing funds from circulation as bundle type 6 variant 0, likewise with no effecting or authorizing data; the entry is nonpositive and its absolute value is the removed amount. Absence, and every pre-v7 transaction, means `zip233_amount = 0`; in a coinbase transaction the total-output definition appends `zip233_amount`. [ZIP 1018](https://zips.z.cash/zip-1018) is the accompanying dev-fund lockbox proposal; keep its funding-policy subject separate from consensus parsing work.

The v7 coinbase bundle is structured effecting data, not an opaque marker. Its fields are `blockHeight` (a nonzero `uint32` equal to the containing block height), `blockSubsidy` (`uint64`), the `mLockboxDeposits` map, length-prefixed miner-chosen `coinbaseData` of at most 94 bytes, miner signals in strictly ascending `signalCode` order, and `pollDigest` only when at least one miner signal is present. Each lockbox entry uses an assigned identifier, has a nonzero value up to `MAX_MONEY`, and must equal that identifier's deposit at the block height; a zero-value deposit is elided, every nonzero assigned deposit is required, and the total may not exceed `blockSubsidy`. The coinbase bundle has no authorizing data, and consensus assigns no meaning to miner signals or `pollDigest` beyond these encoding rules.

ZIP 248 also specifies changes to the ZIP 239 relay interpretation for v7: `MSG_WTX` applies to v5 and later transactions, v7 needs no new inventory type or peer protocol version, and a node must not advertise or provide v7 transactions before it has received the block preceding NU8 activation. Indexers and parsers that consume relayed transactions must therefore handle the same wtxid shape with version-specific transaction decoding.

### Post-quantum transparent coins and Bonsai

[ZIP 273](https://zips.z.cash/zip-0273), [ZIP 274](https://zips.z.cash/zip-0274), and [ZIP 333](https://zips.z.cash/zip-0333) are numbered Draft ZIPs in the zcash/zips index. They are no longer merely open pull requests, but they are still Drafts. ZIP 273 defines transparent post-quantum outputs: format 0, scheme 1 is Bonsai. A PQ output is 42 bytes: value (8 bytes), format (1 byte), scheme (1 byte), and commitment (32 bytes). It is transparent and publicly visible on chain.

ZIP 248 gives legacy and PQ transparent outputs one shared outpoint space, with legacy outputs first. Except for the null-outpoint input of a pre-v7 coinbase transaction, ZIP 273 requires a legacy input to spend a legacy coin; every PQ input must spend a PQ coin and ZIP 248 forbids it from referencing the null outpoint. The usual rules still apply over one coin set: an outpoint must reference an unspent coin and no coin may be spent twice.
A PQ output created by coinbase has the 100-block maturity boundary, and a v7 spend of any coinbase-created output through a legacy transparent or PQ input must have zero legacy transparent and PQ outputs.

ZIP 274 defines Bonsai as a stateless hash-based signature scheme derived from SPHINCS+ and keeping the SLH-DSA structure. A public key is 40 bytes and a signature is 7,812 bytes. Regular and high-volume signing profiles use the same signature format but different positions and budgets: a regular key must not make more than 2^21 signatures and a high-volume key must not make more than 2^28, counted across all copies of the key. Reuse is therefore a budget and key-management constraint, not a verifier-visible one-time flag. A signer that could exceed the regular budget should use a high-volume key. A signer that could exceed the high-volume budget must count signatures in storage that survives restarts and is shared by every copy, and must stop or move to a new key at the budget. ZIP 273 gives a single-key Bonsai input as 7,903 bytes.

ZIP 333 defines derivation of post-quantum transparent keys and destinations. ZIP 273 provisionally assigns Unified Address receiver typecode `0x04` for a post-quantum pay-to-script-hash format 0 receiver. Treat the receiver assignment as provisional while the ZIP is Draft, and do not emit it from an implementation that has not pinned the current text.

### Sapling migration pressure

[ZIP 219](https://zips.z.cash/zip-0219) disables new value entering the Sapling chain value pool from NU8. Sapling value can still leave the pool or move between Sapling notes; coinbase transactions may no longer contain Sapling outputs. This is an operational migration deadline, not a loss of spendability. In the ZIP's analyzed 30-day window ending at height 3,532,124, mining pools that shielded coinbase into Sapling mined about 72% of blocks. In the same window, Zcash Community Grants funding-stream sweeps were 32 transactions totaling about 4,000 ZEC. The ZIP calls out both uses as needing a move to Ironwood before activation, which has now passed on both public networks: the deposit and coinbase restrictions are live consensus rules, not an upcoming deadline. Wallets must not create a transaction that mixes a Sapling output with inputs from outside the Sapling pool, even when the value balance would satisfy consensus, and they should stop creating new Unified Addresses with Sapling receivers.

### ZIP 317 Revision 3

ZIP 317 remains wallet fee guidance, not a consensus validity rule. Revision 2 is Proposed and reduces `marginal_fee` to 1,000 zatoshis per logical action while retaining `grace_actions = 2`. The zcash/zips index marks Revision 3 as Proposed, but the `zip-0317.rst` file itself marks Revision 3 as Draft; treat that as an upstream status inconsistency and pin the exact file revision before implementing. Revision 3 applies to all transaction versions from NU8 activation. It raises `p2pkh_standard_input_size` from 150 to 160 bytes. For v7, the transparent input term is `ceiling((5T + P) / 800)`, where `T` is the encoded legacy transparent input effecting and authorizing bytes including `sighashInfo`, and `P` is the encoded PQ input bytes. The transparent bundle count fields are excluded. The output term uses the size of the `tx_out` field in the transparent bundle effecting data plus 42 bytes per PQ output; without a transparent bundle, `T`, `P`, and the output-size input are zero. On that weighting, ZIP 273 calculates that a 7,903-byte single-key Bonsai input counts as ten input actions. Do not confuse this with node-specific mempool policy: the Zebra v8.0.0 release notes say its implementation counts one logical action per 800 bytes of post-quantum input data and reduces the single-key post-quantum spend minimum to 4,000 zatoshis.

### Post-quantum status

- **Live:** [ZIP 2005](https://zips.z.cash/zip-2005) is Final and quantum-recoverable note plaintexts are live in the Ironwood pool from NU6.3. The ZIP says this does not by itself make the protocol secure against quantum adversaries; it prepares a recovery protocol if existing shielded protocols had to be disabled.
- **Active, but still Draft:** the NU8 items above. They are active on public Testnet and Mainnet, but their ZIP text is not Final.
- **Research only:** post-quantum shielded protocol designs collected in [zcash/pqzcash](https://github.com/zcash/pqzcash). Its README says no decision has been taken to adopt any of them.

What to do with this:

- Say that NU8 is active on Testnet at block 4,726,000 and on Mainnet at block 3,685,000. Do not say it is Final, settled, or evidence that Zcash is quantum-safe.
- Do not infer broad wallet or service readiness from consensus activation. Test the pinned node, indexer, light-wallet server, SDK, and wallet release together.
- Transaction parsers and indexers need v7 support on both public networks now, but should pin the exact Draft text and implementation release rather than copying bytes into undocumented constants.
- For recipient consent, key derivation, signature budgets, address handling, and payment evidence, load [zcash-nu8-bonsai](../../zcash-nu8-bonsai/SKILL.md).
- Block spacing stays 25 seconds. [ZIP 223](https://zips.z.cash/zip-0223) is a Draft proposal for 20 seconds and ZIP 280 does not list it.

## Trace the implementation

For parsing, serialization, sighash, commitments, proof verification, or network-upgrade activation, find the exact production caller and the representation it validates. Determine whether a decoder rejects malformed bytes before semantic checks, whether canonical encodings are required, and which feature gates or upgrade branches are reachable at `H`. Check both accepted and rejected boundary cases. A consensus change needs a rule-level oracle, not only a wallet send test.

Compare independent implementations when useful, such as [Zebra](https://github.com/ZcashFoundation/zebra), [Zakura](https://github.com/zakura-core/zakura) (a Zebra fork with its own `zakura-*` crate family), and the selected wallet's primitives from [librustzcash](https://github.com/zcash/librustzcash) or its zakura forks. `zcashd` is deprecated and halted at its End-of-Support height (3,417,100, before NU6.3) — do not use it as the reference for current consensus behavior. A disagreement starts an investigation; do not pick a winner from implementation popularity. Published vectors, exact byte encodings, and the applicable specification decide the expected result.

### Activation boundary procedure

For a rule first active at height `H`, derive three expected outcomes from the governing specification: just before activation (`H-1`), at activation (`H`), and immediately after (`H+1`). Use the same transaction shape only if that shape is valid to test on both sides; some formats are deliberately unavailable before activation. Pin network parameters and node configuration. When a rule is conditional on transaction version or branch ID, include those fields in the fixture. Record the layer that rejects each invalid case: parser, contextual validation, mempool policy, or block validation.

[ZIP 200](https://zips.z.cash/zip-0200#activation-mechanism) defines consecutive upgrade epochs beginning at activation heights. A reorg across `H` can change which rule set applies to the next block. For applicable transaction formats, signatures commit to a consensus branch ID, so a test that changes only a version byte misses replay-protection behavior. Record the branch ID and selected chain height with every activation fixture.

For v5 transactions, [ZIP 244](https://zips.z.cash/zip-0244#specification) separates the digest of transaction effects (`txid`) from the authorization digest. A focused vector test changes only authorization data and expects the txid to remain stable while the authorization digest changes; changing a recipient output should change the txid. Do not apply that v5 property to a legacy v4 transaction — and for v6, use the ZIP 229 digest updates rather than assuming v5 formulas carry over. Use official vectors and the selected primitive implementation to verify exact bytes rather than relying on a high-level send result.

## Evidence matrix

- Activation: test `H-1`, `H`, and `H+1` for the relevant rule on each supported network.
- Encoding: test a valid vector, malformed length or field, non-canonical representation where relevant, and round-trip behavior only where a round trip is an adequate oracle.
- Verification: test valid and invalid signatures, proofs, or commitments with vectors from the governing rule; identify which layer rejects each case.
- Compatibility: check persisted formats, RPC outputs, and downstream consumers only where the protocol change reaches them — e.g. indexers parsing `valuePools` after NU6.3.
- Review: state the rule, applicable revision, selected code path, vectors run, and configurations not exercised. Do not claim consensus correctness from a green application test suite alone.

## Worked task: v5 transaction effects and authorization

Choose a row from the official [`zip_0244.json` vectors](https://github.com/zcash/zcash-test-vectors/blob/master/test-vectors/json/zip_0244.json), whose columns include transaction bytes, expected `txid`, and expected `auth_digest`. Pin the vector file revision, selected row, primitive library revision, network, and consensus branch ID in the test record. First compare both computed digests with that row's expected values. Then make two controlled mutations of the **decoded fields**, serialize, and recompute:

| Mutation | Expected digest relation | Additional check |
| --- | --- | --- |
| Change only an authorization field that stays parseable, such as a `scriptSig` byte in a vector with a transparent input | Same `txid`, different `auth_digest` | The mutated authorization may fail validity; digest behavior is the oracle here |
| Change an effecting field, such as a recipient output | Different `txid` | Rebuild authorization if testing a valid transaction, rather than treating a broken signature as an encoding failure |

This is a v5 [ZIP 244](https://zips.z.cash/zip-0244#specification) test. Do not use a v4 fixture or infer the property from a wallet's displayed transaction ID. Keep parse success, digest output, signature/proof validity, and block-context validity as separate assertions.

For a network-upgrade test, take the activated height `H` from the selected network parameters and run contextual validation at `H-1`, `H`, and `H+1`. A v5-only format may be rejected before `H`, so use a comparable format where possible and record the rejecting layer when not. Include branch-ID-dependent signatures and a fork that changes the selected height across `H`. This exercises [ZIP 200's activation and replay-protection mechanism](https://zips.z.cash/zip-0200#activation-mechanism), not merely a transaction-version parser branch.

## Sources

Last verified: 2026-12-17.

- [ZIP 259](https://zips.z.cash/zip-0259) (Final): NU7 constants, Mainnet 3543405, Testnet 4465026, `NSM_REISSUANCE_HEIGHT`
- [zcash/zips README.rst](https://github.com/zcash/zips/blob/main/README.rst): "Settled Mainnet Network Upgrade" (NU7, November 6, 2026, 02:34 UTC)
- [ZIP 2003](https://zips.z.cash/zip-2003) (Final), [ZIP 218](https://zips.z.cash/zip-0218) (Final), [ZIP 258](https://zips.z.cash/zip-0258) (Final)
- [zcashd end-of-life notice](https://zcash.github.io/zcash/user/end-of-life.html): halt at block 3417100
- THS `crates/ths-server/src/network.rs` and `CHANGELOG.md` v0.5.0 (`--nu7-height`)
- [ZIP 280](https://zips.z.cash/zip-0280) (Draft): NU8 branch ID, protocol versions, Testnet height 4726000, Mainnet height 3685000
- [ZIP 2005](https://zips.z.cash/zip-2005) (Final), [ZIP 219](https://zips.z.cash/zip-0219) (Draft), [ZIP 248](https://zips.z.cash/zip-0248) (Draft), [ZIP 223](https://zips.z.cash/zip-0223) (Draft)
- [ZIP 273](https://zips.z.cash/zip-0273), [ZIP 274](https://zips.z.cash/zip-0274), [ZIP 333](https://zips.z.cash/zip-0333), [ZIP 374](https://zips.z.cash/zip-0374), [ZIP 239](https://zips.z.cash/zip-0239), [ZIP 2002](https://zips.z.cash/zip-2002), [ZIP 1018](https://zips.z.cash/zip-1018), [ZIP 233](https://zips.z.cash/zip-0233), [ZIP 317](https://zips.z.cash/zip-0317) (all relevant NU8 text re-read on 2026-12-16)
- [zcash/pqzcash](https://github.com/zcash/pqzcash) README and [issue 31](https://github.com/zcash/pqzcash/issues/31)
