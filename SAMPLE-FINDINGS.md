# Sample findings — 6 wallets, checked 2026-12-19

Sample rows are documentation/release-based (primary sources, see
`evidence/`); install-level verification with unfunded test seeds is
Milestone 1–2 work in the planned pilot. Unverified = `unknown`.

Wallets chosen for relevance to post-NU8 migration/recovery:
**Zodl** (flagship mobile), **Zkool** (successor to YWallet, broadest
recovery surface), **Zingo** (mobile+desktop, independent stack),
**Noir Wallet** (only shielded browser extension in the sample, early
Bonsai announcer), **Cake Wallet** (serious multi-coin wallet with
autoshielding), **Ledger** (main hardware path). YWallet itself is
recorded as a legacy seed source: it ended Zcash support at Ironwood
(v1.15.3, Jun 2026) and directs users to Zkool.

## What differs

| Question | Zodl 3.23 | Zkool 6.40.1 | Zingo 3.1.1 |
|---|---|---|---|
| Sapling → Ironwood (private) | In development; shipped path only to public PQ | Shipped (Note Migration) | Not supported (PC explicit) |
| Orchard → Ironwood | Shipped, guided gradual/immediate | Shipped (Note Migration) | Guided (now / scheduled / defer) |
| Bonsai/PQ own balance | Full send/receive/spend | Pay/show PQ (seed accounts) | Pay others only; no own Bonsai |
| Seed restore breadth | Own 24-word only + birthday | 12–24 words, passphrase, legacy keys, UFVK/UIVK | BIP-39/ZIP-316; derivation caveats |
| UFVK export | Yes (3.15+), import view-only (3.18+) | Yes, strongest tooling | Yes, behind device auth |
| CSV history | Previous-year tax file, no txid/memo | Not documented natively | Not found in app |
| Shielded by default | Yes | No (user picks pool) | Yes (Ironwood) |

Second sample round (same day, same schema):

| Question | Noir Wallet 2.2.1 | Cake Wallet 6.7.0 | Ledger (app 3.12.0) |
|---|---|---|---|
| Sapling → Ironwood (private) | Unknown; announced path exits to public Quantum-Safe | Yes, via autoshielding | No shielded path; official path was public unshield (deadline 5 Nov 2026, passed) |
| Orchard → Ironwood | Unknown; no guided tool documented | Yes, automatic denominated, no opt-out | Not in Ledger Wallet; companion unknown |
| Bonsai/PQ own balance | Announced send/receive "where available"; availability/spend unknown | Unknown, unannounced | None, unannounced |
| Seed restore breadth | 12/24-word import; 12-word import does not select Zcash by default | BIP39 12-word default, multi-coin groups; Zashi restore conflict in own docs | 24-word device seed; seed-into-software forbidden by Ledger |
| UFVK export | Yes | Yes (+ view-only import) | Internal only; user export undocumented |
| CSV history | Not documented | Yes native (txid/fee/status) | Desktop yes; shielded coverage unknown |
| Shielded by default | Partial (manual shielding) | Yes mandatory (dust exception) | No (transparent default, private opt-in) |

## Recovery gaps found in the sample

1. **Sapling holders in the flagship wallet have no private exit yet.**
   NU8 closed Sapling deposits on 17 Dec; Zodl's private
   Sapling→Ironwood tool is still in development, so the only shipped
   path publishes amounts permanently to PQ transparent. A community
   guide in the same forum claims the tool already shipped in 3.9.0 —
   contradicted by Zodl's official 18 Dec post. Users can be misled.
2. **Cross-wallet seed restore is not portable by default.** Word-count
   limits (Zodl 24 only), derivation differences (Zecwallet Lite
   non-BIP-44), ZIP-316 internal-change settings, and birth-height
   defaults can each make a restored balance appear smaller or empty.
   No wallet documents a tested restore matrix.
3. **Bookkeeping export lags migration.** UFVK export is now common;
   usable CSV history (txid, memo, current year) is not.
4. **Version floors are a safety field.** Zkool <6.40 is rejected by
   the network post-NU8; store builds may lag GitHub releases. Census
   rows must carry version + channel, not just wallet name.
5. **NU8-ready ≠ Bonsai-ready, and announced ≠ available.** Cake and
   Ledger are NU8-ready with Bonsai absent/unannounced; Noir announced
   Quantum-Safe before NU8 but primary sources do not confirm mainnet
   availability per channel or spending an own Quantum-Safe balance.
6. **Legacy tails have deadlines.** Ledger's Sapling path ran through
   the Zondax app (non-standard derivation), removed 5 Nov 2026; past
   that deadline Ledger itself says recovery is "not guaranteed".
   Hardware Ironwood support does not rescue legacy Sapling balances.
7. **Autoshielding is a design answer to the Sapling gap** (Cake), but
   it removes user control (no opt-out, pauses when closed) and its
   Sapling pacing/thresholds are undocumented.

## What the full census adds

12–18 wallets, install-level rows (own installs, unfunded test seeds),
cross-wallet restore matrix actually executed, right-of-reply for wallet
teams, correction log, and a refresh round — because Bonsai/migration
support is shipping weekly.
