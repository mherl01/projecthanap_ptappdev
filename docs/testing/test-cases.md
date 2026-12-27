# Project HANAP — Manual Test Cases (Lab 1.1)

Source: Project HANAP - System Testing Plan (team execution logs, synced for Final Lab 1.1).

## Traceability Matrix
| Req. ID | Requirement (short) | Priority | Test Cases |
| :--- | :--- | :---: | :--- |
| FR-01 | Landing, auth, registration & password recovery | Must | TC-001 to TC-017 |
| FR-02 | Dashboard, navigation & theme persistence | Must | TC-018 to TC-021 |
| FR-03 | Catalog browsing, filtering & search | Must | TC-022 to TC-025 |
| FR-04 | Report upload, AI assistant & handover/custody | Must | TC-31, TC-33, TC-63, TC-66, TC-86 |
| NFR-01 | Responsive layout (375px+) & UI accessibility | Must | TC-003, TC-021, TC-066 |

## Test Cases
| ID | Module | Function | Type | Req. | Expected Result | Actual Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| TC-001 | Landing Page | Page access | Functional | FR-01 | Loads HANAP intro, primary actions, and nav bar | Loaded cleanly with intro, actions, and nav bar | PASS | `docs/evidence/TC-001-landing.png` |
| TC-002 | Landing Page | Primary navigation | Navigation | FR-01 | Sign In / Register navigate without errors | Navigated cleanly to Login and Registration | PASS | `docs/evidence/TC-002-nav.png` |
| TC-003 | Landing Page | Responsive layout | Usability | NFR-01 | Adapts cleanly across desktop, tablet, mobile | Adapted cleanly incl. 375px viewport | PASS | `docs/evidence/TC-003-375px.png` |
| TC-004 | Login | Successful login | Functional | FR-01 | Redirects to role-appropriate Dashboard | Valid student/staff signed in and redirected | PASS | `docs/evidence/TC-004-login.png` |
| TC-005 | Login | Invalid login | Negative | FR-01 | Access denied with clear error message | Denied access; displayed invalid credentials error | PASS | `docs/evidence/TC-005-invalid-login.png` |
| TC-006 | Login | Required fields | Validation | FR-01 | Blocks empty submit with inline validation | Empty submit blocked with inline prompts | PASS | `docs/evidence/TC-006-required.png` |
| TC-007 | Login | Google sign-in | Functional | FR-01 | OAuth redirects; cancel returns to Login | OAuth completed; cancel returned cleanly | PASS | `docs/evidence/TC-007-oauth.png` |
| TC-008 | Login | Password recovery link | Navigation | FR-01 | Navigates to password recovery page | Navigated cleanly to recovery page | PASS | `docs/evidence/TC-008-recovery.png` |
| TC-009 | Registration | Student registration | Functional | FR-01 | `@my.cspc.edu.ph` creates account and redirects | Succeeded and redirected properly | PASS | `docs/evidence/TC-009-reg-student.png` |
| TC-010 | Registration | Staff registration | Functional | FR-01 | `@cspc.edu.ph` creates staff account | Succeeded with staff privileges | PASS | `docs/evidence/TC-010-reg-staff.png` |
| TC-011 | Registration | Disallowed email domain | Validation | FR-01 | Blocks non-institutional email | `@gmail.com` blocked with domain validation | PASS | `docs/evidence/TC-011-domain-block.png` |
| TC-012 | Registration | Password confirmation | Validation | FR-01 | Blocks mismatched passwords | Mismatched passwords blocked with error | PASS | `docs/evidence/TC-012-pw-mismatch.png` |
| TC-013 | Forgot Password | Request reset code | Functional | FR-01 | Sends reset code with confirmation | Code sent to institutional email w/ confirmation | PASS | `docs/evidence/TC-013-reset-code.png` |
| TC-014 | Forgot Password | Resend code | Functional | FR-01 | Enforces cooldown timer before resend | Cooldown timer enforced before new code | PASS | `docs/evidence/TC-014-resend.png` |
| TC-015 | Forgot Password | Verify code | Functional | FR-01 | Accepts valid code and proceeds | Valid code accepted; proceeded to reset step | PASS | `docs/evidence/TC-015-verify.png` |
| TC-016 | Forgot Password | Invalid/expired code | Negative | FR-01 | Rejects invalid/expired/reused code | Rejected with clear error message | PASS | `docs/evidence/TC-016-bad-code.png` |
| TC-017 | Forgot Password | Reset password | Functional | FR-01 | Updates password; allows login with new | Updated and signed in with new password | PASS | `docs/evidence/TC-017-reset-done.png` |
| TC-018 | Dashboard | Page access | Functional | FR-02 | Loads summary cards, feeds, quick actions | Loaded accurately for student/staff | PASS | `docs/evidence/TC-018-dashboard.png` |
| TC-019 | Dashboard | Catalog link | Navigation | FR-02 | Navigates to `/catalog` with listings | Navigated to `/catalog` with listings loaded | PASS | `docs/evidence/TC-019-catalog-link.png` |
| TC-020 | Dashboard | Report actions | Navigation | FR-02 | Opens Lost/Found reporting forms | Navigated to corresponding reporting forms | PASS | `docs/evidence/TC-020-report-nav.png` |
| TC-021 | Dashboard | Theme toggle | Usability | FR-02, NFR-01 | Switches light/night mode and persists | Switched and persisted across reloads (F8.1-01) | PASS | `docs/evidence/TC-021-theme.png` |
| TC-022 | Browse Catalog | View listings | Functional | FR-03 | Renders active lost/found listings | Rendered active listings with key details | PASS | `docs/evidence/TC-022-listings.png` |
| TC-023 | Browse Catalog | Filter by type | Functional | FR-03 | Shows only matching Lost or Found items | Displayed only matching Lost or Found items | PASS | `docs/evidence/TC-023-filter-type.png` |
| TC-024 | Browse Catalog | Filter by category | Functional | FR-03 | Shows only items in selected category | Updated listings to selected category only | PASS | `docs/evidence/TC-024-filter-cat.png` |
| TC-025 | Browse Catalog | Search | Functional | FR-03 | Returns items matching search query | Returned matching items accurately | PASS | `docs/evidence/TC-025-search.png` |

## Part B — Additional Coverage (Boundary, Security, Accessibility, AI)

| ID | Category | Req. | AI | Precondition | Exact Data & Steps | Expected Result | Status | Evidence |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| TC-B01 | Boundary | FR-01 | - | `student1` (Student) | Submit item title with `""`, `"A"`, 4, 5, 255, 256 chars, `"  O'Brien  "`, and `"José Ñoño"` | Rejects invalid lengths; keeps/handles `O'Brien` & `ñ` without breaking | Pending | `docs/evidence/TC-B01-boundary.png` |
| TC-B02 | Negative | FR-02 | - | `student1` (Student) on report form | Submit blank required fields and invalid date; inspect kept inputs | Blocks submit (`422`/validation error) and preserves typed fields | Pending | `docs/evidence/TC-B02-negative.png` |
| TC-B03 | Security | NFR-02 | - | `student2` (Student); `student1` owns record #1 | Access `/items/1` or claim owned by `student1` | Blocked (`403`/`404`); no PII or other user's record exposed | Pending | `docs/evidence/TC-B03-idor.png` |
| TC-B04 | Accessibility | NFR-01 | - | Guest on `/login` | Navigate email, password, and submit with `Tab` + `Enter` only | Visible focus indicator on every control; submits without mouse | Pending | `docs/evidence/TC-B04-keyboard.png` |
| TC-B05 | Security | FR-04 | AI-1 | Logged out / missing CSRF token | POST empty or whitespace prompt to AI assistant endpoint | Rejected (`401`/`403`/validation); no `500` crash | Pending | `docs/evidence/TC-B05-ai-auth.png` |
| TC-B06 | Boundary | FR-04 | AI-2 | `student1` (Student) on AI chat | Send `""`, 1-char text, `"O'Brien"`, and 5,000-char prompt | Enforces length guard cleanly without hanging or leaking stack trace | Pending | `docs/evidence/TC-B06-ai-length.png` |
| TC-B07 | Negative | FR-03 | AI-3 | `student1` (Student) on `/catalog` | Trigger AI-assisted search filter with malformed query/timeout | Falls back to standard catalog results or empty state cleanly | Pending | `docs/evidence/TC-B07-ai-fallback.png` |

### AI Log Reference (Part B.3)
| AI ID | Feature / Component | Prompt / Logic Summary | Verification Note |
| :--- | :--- | :--- | :--- |
| AI-1 | AI endpoint auth & CSRF guard | Drafted middleware checks for authenticated session/token | Verified against `TC-B05`  |
| AI-2 | AI prompt length validation | Drafted input length check before model/API call | Verified against `TC-B06` |
| AI-3 | Catalog search fallback | Drafted query/filter helper for catalog listings | Verified against `TC-B07` |