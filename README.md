# Zcash Wallet Migration & Recovery Census

A public, reproducible census of what Zcash wallets can actually do after
NU8: migrate shielded funds between pools, restore seeds created in other
wallets, and export viewing keys / transaction history for bookkeeping.

**Status: sample published 2026-12-19, deepened same day to 6 wallets.** This repository is the
proof-of-work artifact for a planned Zcash Community Grants pilot
($3,600, 3 milestones, no startup funding). The full census targets
12–18 wallets. Nothing here is a ranking or a safety verdict on any team:
rows describe observable, dated, sourced behaviour.

## Why now

NU8 activated 17 Dec 2026 (block 3,685,000). Sapling is closed to new
deposits with 252,348 ZEC still inside; Orchard is withdraw-only;
Ironwood is the active shielded pool; Bonsai (post-quantum transparent
addresses) is optional and unevenly supported. Wallet migration and
recovery support is shipping weekly, and users answering "how do I move
my Sapling funds?" or "can I restore this seed elsewhere?" have no
comparable, dated, public record to consult.

## Sample findings (2026-12-19, 6 wallets)

- **Sapling → Ironwood is the gap.** Zkool ships shielded note migration
  between pools; Zodl's private Sapling→Ironwood tool is still
  "in development" (only shipped path publishes amounts to PQ
  transparent); Zingo PC 3.1.1 explicitly does not support it.
- **Recovery breadth differs sharply.** Zkool accepts 12/15/18/21/24-word
  seeds, passphrases, account indexes, UFVK/UIVK and legacy keys; Zodl
  restores only its own 24-word phrase + birthday height; Zingo sits in
  between (BIP-39/ZIP-316 family, derivation differences matter).
- **Bonsai support is uneven.** Zkool can pay and show PQ addresses;
  Zodl ships full PQ send/receive/spend; Zingo can pay a PQ address but
  cannot create/receive/scan/spend its own Bonsai balance.
- **Bookkeeping export is thin everywhere.** UFVK export exists in all
  three; native CSV history is limited (Zodl: previous calendar year tax
  file, no txid/memo) or undocumented (Zkool, Zingo).
- **YWallet is a seed source, not a destination**: it stopped Zcash
  support at Ironwood (v1.15.3, Jun 2026) and directs users to Zkool.
- **Autoshielding closes the Sapling gap where it exists.** Cake Wallet
  autoshields Sapling (and transparent) funds into Ironwood and migrates
  Orchard automatically in denominations — no opt-out, pauses when the
  app is closed. Bonsai is entirely unannounced there: NU8-ready is not
  Bonsai-ready.
- **Browser-extension Bonsai is announced but qualified.** Noir Wallet
  shipped Quantum-Safe send/receive + Legacy/Shield → Quantum-Safe moves
  before NU8, but "where available" is unspecified and no guided
  shielded→shielded migration is documented.
- **Hardware is Ironwood-only.** Ledger signs Ironwood natively
  (desktop, opt-in) and is NU8-ready, but Sapling/Orchard are permanently
  out of scope, Bonsai is absent, and the legacy Zondax Sapling app was
  removed 5 Nov 2026 — past its own recovery deadline.

Full write-up: [SAMPLE-FINDINGS.md](SAMPLE-FINDINGS.md).
Per-wallet evidence tables: [evidence/](evidence/).

## Dataset

- `data/census.csv` / `data/census.json` — one row per wallet, schema v2.
- Every cell is dated and sourced in the evidence notes; unverified
  fields are `unknown`, never guessed.
- License: dataset and report **CC BY 4.0**; any scripts **MIT**.

### Schema v2 (core fields)

`wallet, version_checked, platforms, update_channels,
pool_transparent, pool_sapling, pool_orchard, pool_ironwood, pool_bonsai_pq,
migrate_sapling_to_orchard, migrate_orchard_to_ironwood,
migrate_sapling_to_ironwood, migrate_to_bonsai_pq,
seed_format, restore_cross_wallet, export_ufvk, export_csv_history,
backup_warning_flow, shielded_by_default, checked_date, evidence_file`

## Methodology (reproducible)

1. Fixed checklist (schema above) applied identically to every wallet.
2. Primary sources only for claims: official docs, release notes,
   official forum posts, official repositories. Secondary sources are
   labelled as such in evidence notes and never upgrade a cell alone.
3. Own installs with unfunded test seeds for install-level fields in the
   full census; sample rows are documentation/release-based and say so.
4. Version + date on every row; conflicts between sources are recorded,
   not silently resolved (see Zodl Sapling→Ironwood conflict in
   `evidence/zodl.md`).
5. Wallet teams get a right of reply before full publication;
   corrections are logged publicly in `CORRECTIONS.md`.

## Anti-duplication

- **Migration Check (#668)**: paste-an-address checker. This census is
  install-level: migration paths, cross-wallet seed restore, export —
  behaviour a checker cannot observe.
- **Can I Shield / Cryppit boards**: shielded-support listings. This is a
  dated, versioned dataset with failure modes and a correction log.
- **ZecHub wallet pages**: guidance. This is the measured dataset
  underneath guidance, free for ZecHub to reuse (CC BY 4.0).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Corrections with primary sources
are welcome; wallet teams especially.

## License

Dataset, evidence notes and reports: CC BY 4.0.
Code/scripts: MIT.
