# RIPL shop floor pages

Static pages opened from QR codes on the Reyansh shop floor.

- `index.html` (root) - one shop-floor QR per area: four tiles 5S, Maintenance, Scrap, Production.
  URL: `/?a=<AreaID>[&m=<MachineID>]`; Plant Head / CEO private link adds `#k=<key>`; `&test=1` marks entries as TEST.
  Backend: RIPL 5S Automation Apps Script (ExtApi.gs doPost + ShopFloor.gs).
- `5s/` - the earlier 5S-only page (kept working for the printed posters until they are replaced).

Pull before every push; other folders are maintained separately.

Branch `p1-line-start-shift-close` (08-Dec-2026, not merged): Phase 1 line-leader forms in the Production tile,
LINE START (persons own / contract, start time) and SHIFT CLOSE (output, OT, stop minutes by code). Shown only with
`?p1=1` or when the backend Rules row "SF line start / shift close forms (Y/N)" is Y. Backend: ShopFloorP1.gs.
Merge only after the owner approves Phase 1.
