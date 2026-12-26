# Project HANAP — Manual Test Cases (Lab 1.1)

## Traceability Matrix
| Req. ID | Requirement (short) | Priority | Test Cases |
| :--- | :--- | :---: | :--- |
| FR-01 | User registration & institutional domain check | Must | TC-01, TC-13 |
| FR-02 | Lost/Found report creation & validation | Must | TC-02, TC-03, TC-04 |
| FR-03 | Claim submission, quota & handover custody | Must | TC-05, TC-06, TC-07 |
| FR-04 | HANAP AI Assistant & P2P messaging | Must | TC-08, TC-09, TC-10 |
| NFR-01 | Cross-account access & role route guards (403/401) | Must | TC-11, TC-12, TC-13 |
| NFR-02 | Responsive layout & keyboard/focus accessibility | Must | TC-14, TC-15, TC-16 |

## Test Cases
| ID | Title | Category | Precondition | Steps | Expected Result | Req. | AI | Actual Result | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | Non-CSPC email rejected for staff/admin | Negative | Admin in `#addUserModal` | 1. Try `test@gmail.com` as Staff 2. Submit | Rejected; institutional domain required | FR-01 | - | Pending run | `docs/evidence/TC-01-domain-guard.png` |
| TC-02 | Item title below min length | Negative | Signed in as `student1` | 1. Open `/items/new` 2. Enter `Ab` 3. Submit | Rejected with validation error; no DB insert | FR-02 | - | Pending run | `docs/evidence/TC-02-title-min.png` |
| TC-03 | Item title boundary (4, 5, 255, 256 chars) | Boundary | Signed in as `student1` | 1. Test 4 & 256 chars 2. Test 5 & 255 chars | 4 & 256 rejected; 5 & 255 accepted | FR-02 | - | Pending run | `docs/evidence/TC-03-title-boundary.png` |
| TC-04 | Apostrophe & leading/trailing spaces | Boundary | Signed in as `student1` | 1. Enter `  O'Brien ID  ` 2. Save | Trimmed/handled cleanly; no SQL error | FR-02 | - | Pending run | `docs/evidence/TC-04-name-chars.png` |
| TC-05 | Claim quota enforcement (3-pending cap) | Negative | Disposable user at 3 pending claims | 1. Submit 4th claim | Quota block shown; no extra pending claim | FR-03 | - | Pending run | `docs/evidence/TC-05-quota-cap.png` |
| TC-06 | Custody acceptance & audit trail | Functional | `security_desk` item `Awaiting Receipt` | 1. Click Accept Item | Status `In Custody` + officer & audit entry | FR-03 | - | Pending run | `docs/evidence/TC-06-custody.png` |
| TC-07 | Handover rejection keeps item in custody | Functional | Pending claim in `/admin/handover` | 1. Reject claim -> Cancel 2. Confirm Reject | Removed from queue; item stays in custody | FR-03 | - | Pending run | `docs/evidence/TC-07-handover-reject.png` |
| TC-08 | AI Assistant unauthenticated/CSRF block | Security | Logged out or invalid CSRF token | 1. POST to AI chat endpoint | Rejected (`401`/`403`); no AI response | FR-04 | AI-1 | Pending run | `docs/evidence/TC-08-ai-auth.png` |
| TC-09 | AI Assistant fallback on empty/bad prompt | Negative | Signed in as `student1` | 1. Send whitespace prompt | Clean validation message; no 500 error | FR-04 | AI-2 | Pending run | `docs/evidence/TC-09-ai-empty.png` |
| TC-10 | P2P chat contact masking | Security | Active claim thread | 1. Inspect message preview | Sensitive contact info masked | FR-04 | - | Pending run | `docs/evidence/TC-10-msg-mask.png` |
| TC-11 | Cross-account private record access | Security | `student1` owns item; `student2` logged in | 1. Open `/items/<id>` or claim of `student1` | Blocked (`403`/denied); no PII leaked | NFR-01 | - | Pending run | `docs/evidence/TC-11-idor-check.png` |
| TC-12 | Admin blocked from user routes | Security | Logged in as Admin | 1. Visit `/dashboard`, `/claims`, `/my-reports` | `403` User Dashboard Access Only card | NFR-01 | - | Pending run | `docs/evidence/TC-12-admin-403.png` |
| TC-13 | Expired session on admin batch action & delete guard | Security | Tab A `/admin/reports`, Tab B logged out | 1. Click Approve Batch -> Yes, Proceed | `401` overlay with `/login?auth_required=admin` | FR-01, NFR-01 | - | Pending run | `docs/evidence/TC-13-admin-401.png` |
| TC-14 | Keyboard-only login & modal escape | Accessibility | On `/login` | 1. Tab through inputs/buttons, press Enter | Focus visible; submits without mouse | NFR-02 | - | Pass (guest view check) - 2026-12-27, no errors | `docs/evidence/TC-14-keyboard.png` |
| TC-15 | Mobile 375px no horizontal overflow | Accessibility | DevTools `375px` on Catalog/Admin Users | 1. Check `scrollWidth <= innerWidth` | No clipping; `×` and CTAs reachable | NFR-02 | - | Pass (guest view check) - 2026-12-27, no errors | `docs/evidence/TC-15-mobile-375.png` |
| TC-16 | Dark mode contrast on modals/overlays | Accessibility | `html.dark` active | 1. Open `hanapMessageOverlay` & AI widget | Text/badges readable; zero console errors | NFR-02 | - | Pending run | `docs/evidence/TC-16-dark-mode.png` |