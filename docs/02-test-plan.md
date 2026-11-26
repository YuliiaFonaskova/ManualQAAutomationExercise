# Test Plan — Automation Exercise (Manual QA)

**Project:** Manual QA Portfolio — Automation Exercise  
**Target Web UI:** `https://automationexercise.com/`  
**Target API:** `https://automationexercise.com/api_list`  
**Reference Document:** [01-product-and-risk-analysis.md](./01-product-and-risk-analysis.md)  
**Test Design Lead / QA Engineer:** Yuliia Fonaskova  

---

## 1. Test Objectives

1. Verify end-to-end functional correctness of core e-commerce user flows: registration, login/logout, catalog browsing, search & filtering, product reviews, cart management, checkout, mock payment, and invoice download.
2. Identify high-impact UI, functional, validation, and integration defects using structured test design techniques and **Chrome DevTools** (`Network`, `Console`, `Application`, responsive emulation).
3. Validate the 14 REST API scenarios from `/api_list` in **Postman**, specifically checking contract compliance and discrepancies between HTTP transport status codes and JSON `responseCode` fields.
4. Ensure consistent layout and usability across the three primary desktop browsers (**Google Chrome**, **Mozilla Firefox**, **Microsoft Edge**) and mobile viewports.

---

## 2. Scope Summary

- **In-Scope:** All functional modules defined in [01-product-and-risk-analysis.md](./01-product-and-risk-analysis.md#4-testing-scope), cross-browser verification (`Chrome`, `Firefox`, `Edge`), responsive layout checks (`Desktop` + `Mobile` DevTools viewports), and Postman API suite (`/api_list`).
- **Out-of-Scope:** Automated test code, real payment gateway clearing, third-party ad-network behavior (except UI-blocking overlays), performance/load testing, and real SMTP inbox delivery.

---

## 3. Test Approach & Test Design Techniques

To demonstrate systematic test coverage rather than ad-hoc clicking, formal test design techniques are mapped directly to product modules:

| Technique | Applied Modules / Fields | Why This Technique Fits |
| :--- | :--- | :--- |
| **Equivalence Partitioning (EP)** | Email formats (`Signup`, `Login`, `Newsletter`, `Contact Us`), card fields, password inputs, search queries, file upload types | Groups valid and invalid input classes cleanly without redundant cases |
| **Boundary Value Analysis (BVA)** | Product `Quantity` input (`-1`, `0`, `1`, large integers), text length limits, card CVC/month/year boundaries | Catches off-by-one, zero/negative quantity, and field-length truncation bugs |
| **Decision Table Testing** | Checkout flow combinations (`Guest` vs. `Logged-in` × `Empty Cart` vs. `Non-empty Cart` × `Valid` vs. `Invalid Payment`) | Ensures every business rule combination in the purchase funnel has an explicit expected outcome |
| **State Transition Testing** | User account lifecycle (`Unregistered → Active → Logged Out → Deleted → Login Attempt`); Cart persistence (`Guest Cart → Auth → Merged/Retained Cart → Order Placed → Empty Cart`) | Validates state integrity across navigation, page reloads, and authentication transitions |
| **Exploratory Testing (Session-Based)** | All modules with Chrome DevTools open | Uncovers unexpected edge cases, console errors, broken network calls, and third-party ad layout interference |

---

## 4. Test Environments & Browser Matrix

Testing is performed manually on Windows against the live public demo environment (`https://automationexercise.com/`).

### Desktop Browsers (Primary Matrix)
| Browser | Scope of Execution |
| :--- | :--- |
| **Google Chrome (Latest)** | Full scripted test case execution, exploratory testing, DevTools (`Network`, `Console`, `Application`), responsive viewport checks |
| **Mozilla Firefox (Latest)** | Cross-browser smoke & core purchase funnel (`Catalog → Cart → Checkout → Payment`), CSS/form rendering, file upload & JS alert handling |
| **Microsoft Edge (Latest)** | Cross-browser smoke & core purchase funnel, header navigation, invoice download, footer subscription |

### Viewport & Responsive Matrix (via Chrome DevTools Device Mode)
| Viewport Category | Target Resolution | Focus Areas |
| :--- | :--- | :--- |
| **Desktop Wide** | `1920 × 1080` | Full layout, sidebar alignment, multi-column product grid |
| **Laptop Standard** | `1366 × 768` | Header menu wrapping, above-the-fold CTAs, cart table readability |
| **Mobile Portrait** | `390 × 844` / `375 × 667` | Hamburger menu, horizontal overflow, sticky/ad overlap over `Add to cart` & `Proceed To Checkout` |

### API Testing Environment
- **Tool:** Postman Desktop
- **Collection & Env:** `api-testing/automation-exercise.postman_collection.json`, `api-testing/automation-exercise.postman_environment.json`
- **Payload Format:** `multipart/form-data` (as required by the backend for `POST`/`PUT`/`DELETE` endpoints)

---

## 5. Entry & Exit Criteria

### Entry Criteria
- `docs/01-product-and-risk-analysis.md` approved and risk priorities defined.
- SUT (`https://automationexercise.com/`) and `/api_list` are reachable in target browsers.
- Checklist (`checklists/functional-and-ui-checklist.md`), Test Cases (`test-cases/*.md`), and Postman Collection are ready for execution.

### Exit Criteria
- **100%** of planned functional checklist items and test cases executed (status recorded as `Pass`, `Fail`, or `Blocked`).
- **100%** of the 14 `/api_list` endpoints executed in Postman and documented in `api-testing/api-test-report.md`.
- Every discovered defect logged in `bug-reports/` with reproducible steps, Severity/Priority, and DevTools/screenshot evidence.
- Final metrics and release quality recommendation summarized in `docs/03-test-summary-report.md`.

---

## 6. Defect Classification Policy

### Severity (Technical / Functional Impact)
- **Critical (Blocker):** Core e-commerce funnel completely blocked (e.g., cannot register, cannot add to cart, checkout/payment crashes, invoice unavailable) with no workaround.
- **High (Major):** Major feature broken or produces wrong business data (e.g., wrong cart total calculation, guest cart lost on login, API returns misleading contract error) with difficult workaround.
- **Medium (Moderate):** Non-blocking functional issue or form validation gap where a workaround exists (e.g., missing error message on invalid field, minor filter glitch).
- **Low (Minor / Cosmetic):** UI misalignment, typo, non-blocking console warning, or minor responsive spacing issue.

### Priority (Business Fix Order)
- **P1 (Urgent):** Must be fixed immediately — directly blocks revenue/checkout or user registration.
- **P2 (High):** Fix in current release cycle — degrades conversion, trust, or catalog discoverability.
- **P3 (Medium):** Fix in upcoming sprint — moderate UX/validation improvement.
- **P4 (Low):** Fix when capacity permits — cosmetic polish.

---

## 7. Test Deliverables

| Deliverable | Path | Status |
| :--- | :--- | :--- |
| Product & Risk Analysis | `docs/01-product-and-risk-analysis.md` | Completed |
| Test Plan | `docs/02-test-plan.md` | Completed |
| Functional & Responsive Checklist | `checklists/functional-and-ui-checklist.md` | Ready for Execution |
| Detailed Test Cases (4 Modules) | `test-cases/01..04-*.md` | Ready for Execution |
| Bug Reports & DevTools Evidence | `bug-reports/` | Pending Execution |
| Postman Collection & Env | `api-testing/*.json` | Ready for Execution |
| API Test Report | `api-testing/api-test-report.md` | Pending Execution |
| Test Summary Report | `docs/03-test-summary-report.md` | Pending Execution |
