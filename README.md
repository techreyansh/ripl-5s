# RIPL shop floor pages

Static pages opened from QR codes on the Reyansh shop floor.

- `index.html` (root) - one shop-floor QR per area: four tiles 5S, Maintenance, Scrap, Production.
  URL: `/?a=<AreaID>[&m=<MachineID>]`; Plant Head / CEO private link adds `#k=<key>`; `&test=1` marks entries as TEST.
  Backend: RIPL 5S Automation Apps Script (ExtApi.gs doPost + ShopFloor.gs).
- `5s/` - the earlier 5S-only page (kept working for the printed posters until they are replaced).

Pull before every push; other folders are maintained separately.
