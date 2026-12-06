# OBA Farm OS — Poultry first release

## Purpose
A mobile-first, local-first poultry recordkeeping module being developed on the `integration/poultry-first` branch of `genzchamp/Obaagrotech`.

## Open the module
After GitHub Pages publishes this branch/path, the file is available at:
`/Obaagrotech/poultry/` (directory index resolves to `index.html`).

## Included in this first build
- Multiple flock batch profiles
- Daily flock observations: live count, deaths, feed, water, weight, eggs and notes
- Health and vaccination task records with dates and status
- Feed stock intake records (stock deduction/reconciliation is not yet implemented)
- Income and expense ledger
- Dashboard summaries
- JSON export and restore
- Browser-local persistence

## Data and safety limitations
- Data is stored in the browser's localStorage on the current device/browser. It is not cloud-synchronised, encrypted, or shared across devices.
- Export backups regularly. Clearing browser/site data can erase records.
- The dashboard's total live count is calculated from flock starting quantities and daily records. For reliable figures, record a current live count periodically and avoid entering duplicate daily death records.
- Feed intake is logged separately from feed stock; inventory balances are not automatically deducted yet.
- Finance summaries are simple totals of manually entered transactions, not audited accounts.
- Health records are recordkeeping only. The module does not diagnose disease, prescribe drugs, or determine vaccine schedules. Confirm veterinary decisions with a qualified poultry professional.
- This is a pilot build. Test with sample records before using it for business-critical decisions.

## Next validation tasks
1. Test batch creation, editing and deletion.
2. Test chronological mortality calculations, including a manual live-count correction.
3. Test backup export and restore.
4. Test on Android Chrome at narrow screen widths.
5. Test offline reopening after a successful initial page load and verify the service worker cache rules.
6. Conduct farmer interviews and observe actual recordkeeping workflows before adding more features.
