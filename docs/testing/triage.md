# Project HANAP — Defect Triage Plan (Lab 1.1)

## Triage Rules & Severity SLA
- **Blocker / Critical (P1):** Auth bypass, 403/401 route guard failure, data/PII exposure, or crash on core flows. Fix immediately and retest before PR merge.
- **Major / High (P2):** Broken claim quota, incorrect handover state, or AI fallback failure. Fix within the 16-hour triage window.
- **Minor / Medium (P3):** Non-blocking UI clipping, spacing, or dark-mode contrast tweaks. Log and schedule post-Lab 1.1 if P1/P2 are clear.
- **Trivial / Low (P4):** Copy polish or documentation notes.

## 16-Hour Triage Schedule
| Window (Hours) | Focus / Gate | Owner | Exit Criteria |
| :---: | :--- | :--- | :--- |
| 00:00 - 02:00 | Environment & baseline smoke check | Merly Tayoyo Ramas | Local app boots; `docs/testing/` files committed on `docs/lab1-manual-testing` |
| 02:00 - 06:00 | Functional & boundary runs (`TC-01` to `TC-07`) | Merly Tayoyo Ramas, Janel | Evidence saved in `docs/evidence/`; any failures logged as `DEF-xxx` |
| 06:00 - 10:00 | AI, auth & access-control checks (`TC-08` to `TC-13`) | Jake Roi Eloreta | `401`/`403` guards and CSRF/quota checks verified; P1/P2 assigned |
| 10:00 - 13:00 | Accessibility & responsive audit (`TC-14` to `TC-16`) | John Paul Rendon | `375px` layout, keyboard flow, and dark-mode contrast checked |
| 13:00 - 15:00 | Bug fixes & retest pass | Jake Roi Eloreta, Merly Tayoyo Ramas | Open P1/P2 defects resolved; `Retest` updated in `defect-log.md` |
| 15:00 - 16:00 | Final sign-off & PR review | Merly Tayoyo Ramas | Zero open P1/P2 blockers; branch pushed and ready for PR |

## Release Gate Checklist
- [ ] All 16 test cases (`TC-01` to `TC-16`) have status and evidence links in `test-cases.md`
- [ ] `defect-log.md` summary table matches detailed `DEF-xxx` entries
- [ ] No unmasked PII or credentials inside `docs/evidence/` screenshots