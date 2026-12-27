# Defect Triage Log — 16-Hour Fix Window (Lab 1.1)

Total estimated hours across H-01 to H-15: **27.75h** | Fix window: **16.00h** | Deferred total: **11.75h**

| Order | Defect ID | Defect Summary | Where | Severity | Priority | Est. Hrs | Running Total | Status / Action | Deferral Justification (1 sentence if deferred) |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| 1 | H-01 | IDOR via URL `:id` | `/requests/:id` | Critical | P1 | 2.00 | 2.00h | Fix in window | - |
| 2 | H-04 | Password written to server log | Server log | Critical | P1 | 1.00 | 3.00h | Fix in window | - |
| 3 | H-11 | DB stack trace & creds exposed | All pages | Critical | P1 | 1.00 | 4.00h | Fix in window | - |
| 4 | H-12 | Logout via GET link (CSRF/img) | Navigation bar | Critical | P1 | 1.00 | 5.00h | Fix in window | - |
| 5 | H-05 | Missing CSRF token on request form | `/requests/new` | Major | P1 | 2.00 | 7.00h | Fix in window | - |
| 6 | H-07 | Duplicate request on F5 refresh | `/requests` | Major | P2 | 1.50 | 8.50h | Fix in window | - |
| 7 | H-13 | Mobile horizontal overflow on table | `/requests` | Major | P2 | 1.00 | 9.50h | Fix in window | - |
| 8 | H-10 | Focus outlines removed globally | All pages | Major | P2 | 0.50 | 10.00h | Fix in window | - |
| 9 | H-06 | Color-only status pills (no text) | `/requests` | Minor | P3 | 1.50 | 11.50h | Fix in window | - |
| 10 | H-09 | Slow queue load (9s vs 2s NFR) | `/admin/queue` | Major | P2 | 4.00 | 15.50h | Fix in window | - |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 11 | H-03 | 500 error on empty monthly report | `/admin/reports/monthly` | Major | P2 | 3.00 | 18.50h | Deferred | Deferred past the 16-hour cap because it only hits the office head at month end on empty months and does not block the showcase. |
| 12 | H-08 | Garbled `ñ` in Excel CSV export | `/admin/export` | Minor | P3 | 2.00 | 20.50h | Deferred | Deferred because UTF-8 CSV data remains intact and users can open it with UTF-8 import as a workaround. |
| 13 | H-14 | Queue timestamps in UTC (8h behind) | `/admin/queue` | Minor | P3 | 2.00 | 22.50h | Deferred | Deferred because time offset is a known display issue that does not block core request processing during the demo. |
| 14 | H-15 | Bulk import fails >1,000 rows | `/admin/import` | Major | P3 | 5.00 | 27.50h | Deferred | Deferred because bulk import is planned for next semester and is not shown at the Round 2 showcase. |
| 15 | H-02 | Typo `"Registar Office"` heading | `/login` | Trivial | P4 | 0.25 | 27.75h | Deferred | Deferred because it is a minor cosmetic typo with zero functional or security impact on the showcase. |

## Known Issues (for README.md in Lab 16)
* `H-03`, `H-08`, `H-14`, `H-15`, and `H-02` are deferred past the 16-hour window and should be documented under **Known issues** in `README.md` with their deferral reasons[cite: 6, 7].