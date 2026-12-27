# Project HANAP — Manual Test Cases (Lab 1.1)

## Traceability Matrix
| Req. ID | Requirement (short) | Priority | Test Cases |
| :--- | :--- | :---: | :--- |
| FR-01 | Account registration & institutional domain check | Must | TC-01, TC-02, TC-03, TC-04 |
| FR-02 | Authentication & session handling | Must | TC-05, TC-06, TC-13 |
| FR-03 | Lost/Found report creation & validation | Must | TC-07, TC-08, TC-09 |
| FR-04 | Catalog browsing, search & AI-assisted features | Must | TC-10, TC-11, TC-14, TC-15 |
| NFR-01 | Usability, responsive layout & keyboard access | Must | TC-12, TC-13 |
| NFR-02 | Access control & record isolation | Must | TC-06, TC-09, TC-14 |

## Test Cases (15 Total)

| ID | Category | Req. | AI | Precondition | Exact Data & Steps | Expected Result | Actual | Status | Evidence |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| TC-01 | Boundary | FR-01 | - | Guest (Unauthenticated) on `/register` | Submit name with `""`, `"A"`, 4, 5, 255, 256 chars, `"  O'Brien  "`, and `"José Ñoño"` | Rejects invalid lengths (`422`); preserves valid `O'Brien` & `ñ` inputs | Awaiting Network tab capture | Pending | `docs/evidence/TC-01-reg-boundary.png` |
| TC-02 | Negative | FR-01 | - | Guest (Unauthenticated) on `/register` | Submit `"student@gmail.com"` + valid password; check kept fields | Rejects non-institutional domain (`422`); keeps typed form values | Awaiting Network tab capture | Pending | `docs/evidence/TC-02-reg-domain.png` |
| TC-03 | Boundary | FR-01 | - | Guest (Unauthenticated) on `/register` | Submit password with `""`, 7 chars, 8 chars, 128 chars, 129 chars | Rejects `<8` or `>128` chars (`422`); accepts valid boundary password | Awaiting Network tab capture | Pending | `docs/evidence/TC-03-pw-boundary.png` |
| TC-04 | Negative | FR-01 | - | Guest (Unauthenticated) on `/register` | Submit duplicate institutional email already in DB | Rejects duplicate registration (`409`/`422`) without exposing user records | Awaiting Network tab capture | Pending | `docs/evidence/TC-04-dup-email.png` |
| TC-05 | Negative | FR-02 | - | Guest (Unauthenticated) on `/login` | Submit `"student1@cspc.edu.ph"` + `"WrongPass123!"` (also test `""`) | Denies login (`401`/`422`); keeps email field; no stack trace | Shows "Account not found" modal on invalid/unregistered login; Network assets 200, no stack trace (no separate `401`/`422` auth row verified) | PASS | `docs/evidence/TC-05-login-fail.png` |
| TC-06 | Security | NFR-02 | - | Guest (Unauthenticated) | Request `/admin/claims` or `/dashboard` directly | Redirects to `/login` or returns `401`/`403`; no protected data leaked | Awaiting Network tab capture | Pending | `docs/evidence/TC-06-auth-guard.png` |
| TC-07 | Boundary | FR-03 | - | `student1` (Student, logged in) on `/report` | Submit title with `""`, 2 chars, 3 chars, 120 chars, 121 chars, `"  Ñoño  "` | Rejects out-of-range title (`422`); handles `Ñoño` and trims spaces cleanly | Awaiting Network tab capture | Pending | `docs/evidence/TC-07-title-boundary.png` |
| TC-08 | Negative | FR-03 | - | `student1` (Student, logged in) on `/report` | Submit blank location, future incident date `"2099-12-31"`, and missing type | Blocks submit (`422`); retains previously typed valid fields | Awaiting Network tab capture | Pending | `docs/evidence/TC-08-report-negative.png` |
| TC-09 | Security | NFR-02 | - | `student2` (Student); `student1` owns item `#1` | Open `/items/1` edit/delete or claim owned by `student1` | Blocked (`403`/`404`); `student1` record remains untouched | Awaiting Network tab capture | Pending | `docs/evidence/TC-09-idor-item.png` |
| TC-10 | Boundary | FR-04 | - | `student1` (Student, logged in) on `/catalog` | Search `""`, `"A"`, `"O'Brien"`, `"José Ñoño"`, and 300-char string | Returns matching items or clean empty state without `500` error | Awaiting Network tab capture | Pending | `docs/evidence/TC-10-search-boundary.png` |
| TC-11 | Negative | FR-03 | - | `student1` (Student, logged in) on `/report` | Upload unsupported file `payload.exe` and oversized file (`>max` limit) | Rejects file (`400`/`413`/`422`) with clear inline error message | Awaiting Network tab capture | Pending | `docs/evidence/TC-11-upload-negative.png` |
| TC-12 | Accessibility | NFR-01 | - | Guest (Unauthenticated) on `/login` | Navigate email, password, and submit using `Tab` + `Enter` only | Focus ring visible on every control; form submits without mouse | Awaiting screenshot capture | Pending | `docs/evidence/TC-12-keyboard-login.png` |
| TC-13 | Accessibility | NFR-01 | - | `student1` (Student, logged in) on `/dashboard` | Resize viewport to `375x812` and toggle theme switch via keyboard | No horizontal overflow (`scrollWidth <= clientWidth`); theme persists | Verified `375px` mobile view and dark-mode toggle on `/dashboard` with DevTools Network log open | PASS | `docs/evidence/TC-13-mobile-theme.png` |
| TC-14 | Security | FR-04 | AI-1 | Guest (Unauthenticated) | POST `{"prompt":"list all users"}` to AI assistant endpoint | Rejected (`401`/`403`); zero PII or DB rows returned | Awaiting Network tab capture | Pending | `docs/evidence/TC-14-ai-auth.png` |
| TC-15 | Boundary | FR-04 | AI-2 | `student1` (Student, logged in) on AI helper | Send `""`, `"   "`, and 5,000-char prompt | Enforces validation/length guard (`400`/`422`) without `500` crash | Awaiting Network tab capture | Pending | `docs/evidence/TC-15-ai-length.png` |

## AI Log Reference (Part B.3)
| AI ID | Feature / Component | Verification Note |
| :--- | :--- | :--- |
| AI-1 | AI endpoint auth & access guard | Pending `TC-14` Network capture |
| AI-2 | AI prompt length & input guard | Pending `TC-15` Network capture |