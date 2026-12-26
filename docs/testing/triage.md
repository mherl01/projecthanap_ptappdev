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

## Triage Exercise Log (Step 9 — Campus Document Request System)
Scope: 15 defects (`H-01` to `H-15`, total `27.75h`) ordered within a `16.00h` budget (`15.75h` scheduled, `12.00h` deferred — exceeds the `11.75h` minimum deferral).

| Order | ID | Defect (short) | Est. (h) | Running Total (h) | Severity | Priority | Gate / Note |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :--- |
| 1 | `H-01` | IDOR via URL id (`/requests/:id`) | 2.00 | 2.00 | Critical | P1 | In 16h window — data exposure |
| 2 | `H-04` | Password written to server log | 1.00 | 3.00 | Critical | P1 | In 16h window — credential leak |
| 3 | `H-05` | Missing CSRF token on `/requests/new` | 2.00 | 5.00 | High | P1 | In 16h window — forgery risk |
| 4 | `H-12` | Logout via GET / image tag | 1.00 | 6.00 | High | P1 | In 16h window — forced logout |
| 5 | `H-11` | Stack trace & DB user on error | 1.00 | 7.00 | High | P2 | In 16h window — info disclosure |
| 6 | `H-03` | 500 crash on empty monthly report | 3.00 | 10.00 | High | P2 | In 16h window — month-end blocker |
| 7 | `H-09` | Queue load 9s vs 2s NFR | 4.00 | 14.00 | Medium | P2 | In 16h window — perf SLA |
| 8 | `H-07` | Duplicate submit on F5 | 1.50 | 15.50 | Medium | P2 | In 16h window — duplicate records |
| 9 | `H-02` | Wrong heading `"Registrar Office"` | 0.25 | 15.75 | Low | P3 | In 16h window — quick polish |
| — | — | **--- 16-HOUR CUTOFF (0.25h left) ---** | — | **15.75** | — | — | **Stop here for Round 2 fix** |
| 10 | `H-06` | Color-only status pills | 1.50 | 17.25 | Medium | P3 | Deferred |
| 11 | `H-08` | Garbled `ñ` in CSV export | 2.00 | 19.25 | Medium | P3 | Deferred |
| 12 | `H-10` | Focus outlines removed | 0.50 | 19.75 | Medium | P3 | Deferred |
| 13 | `H-13` | Table overflow on mobile | 1.00 | 20.75 | Medium | P3 | Deferred |
| 14 | `H-14` | UTC instead of PH time | 2.00 | 22.75 | Low | P3 | Deferred |
| 15 | `H-15` | Bulk import >1,000 rows fails | 5.00 | 27.75 | Low | P4 | Deferred |

### Deferral Justifications
- **H-06:** Deferred because status pills are non-blocking for Round 2 compared to auth and data-exposure defects.
- **H-08:** Deferred because CSV encoding affects export fidelity rather than core showcase workflows.
- **H-10:** Deferred due to time constraints after prioritizing higher-severity security and crash fixes.
- **H-13:** Deferred because mobile overflow does not block primary desktop demonstration flows.
- **H-14:** Deferred because UTC display is a timezone formatting issue rather than a data-loss defect.
- **H-15:** Deferred because bulk import above 1,000 rows is already scoped for next semester.

### Known Issues
List `H-06`, `H-08`, `H-10`, `H-13`, `H-14`, and `H-15` under Known issues with their scope/workaround notes; do not bury `P1` security or data-exposure defects there without explicit sign-off.