# Manual QA Portfolio — Automation Exercise (UI + API)

A dedicated **Manual Quality Assurance** portfolio repository demonstrating structured requirements & risk analysis, formal test design, cross-browser & responsive testing, Chrome DevTools investigation, and REST API testing in Postman.

- **System Under Test (Web UI):** [`https://automationexercise.com/`](https://automationexercise.com/)
- **System Under Test (REST API):** [`https://automationexercise.com/api_list`](https://automationexercise.com/api_list)
- **Scope Constraint:** **100% Manual QA artifacts** (zero automated test code).
- **Author:** Yuliia Fonaskova — QA Engineer with 6+ years of e-commerce operations experience (Content Manager & Head of E-commerce Department).

---

## Project Status

| Phase | Status |
| :--- | :--- |
| 1. Product & Risk Analysis | Completed |
| 2. Test Plan & Test Design | Completed |
| 3. Checklists & Detailed Test Cases | Ready for Execution |
| 4. Exploratory Testing & Bug Reports | Pending Execution |
| 5. API Testing in Postman (`/api_list`) | Pending Execution |
| 6. Final Test Summary Report | Pending Execution |

---

## E-Commerce QA Focus Areas

Drawing on hands-on e-commerce domain experience, test coverage prioritizes business-critical conversion and catalog integrity risks:
- **Conversion Funnel Continuity:** Guest cart persistence across the mandatory `Register / Login` checkout gate.
- **Pricing & Quantity Integrity:** Boundary checks (`-1`, `0`, `1`, `4`, non-numeric) on product quantities and line-item totals.
- **Checkout, Mock Payment & Post-Purchase:** Delivery/billing address verification, card field validation, order confirmation, and invoice file download.
- **Catalog & Discovery:** Category hierarchy (`Women`, `Men`, `Kids`), Brand counts vs. grid results, and keyword search edge cases.
- **API Contract Hygiene:** Validating actual HTTP transport status codes against embedded JSON `responseCode` fields across all 14 `/api_list` scenarios.

---

## Test Design Techniques Applied

- **Equivalence Partitioning (EP):** Email formats, search queries, registration inputs, payment fields, file attachments.
- **Boundary Value Analysis (BVA):** Quantity inputs, password length boundaries, expiry month/year edges.
- **Decision Table Testing:** Checkout authorization × cart state × payment validation combinations.
- **State Transition Testing:** Account lifecycle (`Unregistered → Active → Logged Out → Deleted → Login Attempt`) and Cart lifecycle (`Guest → Authenticated → Order Placed → Empty`).

---

## Tools & Test Environment

- **Browsers:** Google Chrome, Mozilla Firefox, Microsoft Edge (Desktop)
- **Responsive Emulation:** Chrome DevTools Device Mode (`1920×1080`, `1366×768`, `390×844`)
- **Diagnostics:** Chrome DevTools (`Network`, `Console`, `Application`)
- **API Testing:** Postman Desktop

---

## Repository Structure

```text
ManualQAAutomationExercise/
├── README.md
├── docs/
│   ├── 01-product-and-risk-analysis.md   # E-commerce product map, In/Out-of-Scope, Risk Matrix
│   └── 02-test-plan.md                   # Strategy, test design mapping, browser matrix, criteria
├── checklists/
│   └── functional-and-ui-checklist.md    # Cross-browser & responsive functional coverage checklist
└── test-cases/
    ├── 01-auth-and-account.md            # Registration, login, logout, account deletion
    ├── 02-catalog-and-search.md          # Catalog, categories, brands, search, reviews
    ├── 03-cart-and-checkout.md           # Cart math, checkout decision table, payment, invoice
    └── 04-contact-and-forms.md           # Contact Us (file upload + JS alert), newsletter
```

> **Upcoming deliverables (post-execution):** verified defect reports with DevTools screenshots (`bug-reports/`), exported Postman collection + API test report (`api-testing/`), and the final `docs/03-test-summary-report.md`.
