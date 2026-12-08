# OBA Farm OS — Poultry pilot

## Purpose
A mobile-first, local-first poultry recordkeeping module developed on the `integration/poultry-first` branch of `genzchamp/Obaagrotech`. This is a pilot for farmer testing, not yet a production release.

## Open the module
The preview file is `poultry/index.html`. The branch preview previously shared with the founder is:
`https://raw.githack.com/genzchamp/Obaagrotech/integration/poultry-first/poultry/index.html`

## Current pilot features
- Multiple flock batch profiles, with placement age entered in weeks or days and current age displayed in weeks + days.
- Daily flock observations: live count, deaths, feed used, water, weight, eggs and notes. The record date is assigned automatically after Nigeria online-time verification.
- Health and vaccination records with date-based suggested status: future = Upcoming, past = Completed, today = Needs review. Farmers can override the suggested status.
- Dashboard alerts for tasks within seven days, due today/tomorrow and overdue tasks. Optional browser notifications are permission-based and are checked while the page is open.
- Feed inventory summary: total feed received less feed consumed in daily records gives an overall estimated available balance.
- Farm finance ledger with income, expenses and net balance.
- JSON export and restore.
- Browser-local persistence.

## Date and notification behaviour
- The app requests the current date from an online Africa/Lagos time service rather than using the phone's date for daily records.
- Daily record saving is blocked until online time is verified. If the time service is unavailable, the interface reports the issue; the user should reconnect and retry.
- The daily record date is not manually entered.
- Browser notifications require explicit permission. They are not guaranteed while the browser/app is closed; reliable background push notifications would require a future service worker/push backend.

## Data and safety limitations
- Records are stored in localStorage on the current device/browser. There is no account, cloud sync, multi-device sharing or encrypted backup. Export backups regularly.
- Feed balance is an overall quantity estimate. Daily feed consumption reduces total available feed, but the pilot does not yet reconcile consumption by feed type or flock, nor prevent negative stock.
- Finance summaries are manually entered totals, not audited accounts or profit calculations.
- Health records are for scheduling and recordkeeping only. The app does not diagnose disease, prescribe medication or determine vaccination schedules. Confirm veterinary decisions with a qualified poultry professional.
- The dashboard's live bird count is calculated from flock starting quantities and daily records. Record current live counts periodically and avoid duplicate mortality entries.
- This is a pilot build. Do not rely on it as the sole source for business-critical farm decisions until it has been tested with real farmers.

## Validation before merge
1. Create, edit and delete flock batches; test placement ages entered in both days and weeks.
2. Verify current flock age across placement dates and online date changes.
3. Confirm daily records receive the verified Nigeria date and cannot be saved before time verification.
4. Test health status suggestions for past, current and future dates, plus manual overrides.
5. Test alerts at seven, three, one and zero days, and overdue review cases.
6. Test browser notification permission and document that background delivery is not guaranteed.
7. Add feed stock, record feed usage and verify the overall available balance.
8. Record income and expenses and verify net balance.
9. Test JSON backup export and restore.
10. Test on Android Chrome at narrow screen widths and check browser console errors.
11. Conduct farmer interviews and observe actual recordkeeping workflows before adding more features.
