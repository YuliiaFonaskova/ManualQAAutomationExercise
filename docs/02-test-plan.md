# Test Plan: Automation Exercise

Web store: `https://automationexercise.com/`  
API docs: `https://automationexercise.com/api_list`  
Based on: [01-product-and-risk-analysis.md](./01-product-and-risk-analysis.md)  
Author: Yuliia Fonaskova

## 1. Goals

1. Check the main e-commerce user flows from start to finish: registration, login/logout, catalog browsing, filters and search, reviews, cart, checkout, mock payment, and invoice download.
2. Catch functional, validation, layout, and console/network bugs using Chrome DevTools and formal test design techniques.
3. Test all 14 REST API scenarios from `/api_list` in Postman, paying close attention to real HTTP status codes vs. JSON `responseCode`.
4. Verify the store works properly in Chrome, Firefox, and Edge, as well as on mobile screen sizes.

## 2. Scope

- **In scope:** All store modules from [01-product-and-risk-analysis.md](./01-product-and-risk-analysis.md), cross-browser checks (`Chrome`, `Firefox`, `Edge`), responsive checks in Chrome DevTools, and Postman API testing (`/api_list`).
- **Out of scope:** Automated test code, real payment gateways, third-party ad behavior (unless it blocks site buttons), load testing, and real email delivery.

## 3. Test design techniques

- **Equivalence Partitioning (EP):** Used for email inputs (signup, login, reviews, Contact Us, newsletter), invalid login combinations, search queries, and card fields.
- **Boundary Value Analysis (BVA):** Used for product quantity (`-1`, `0`, `1`, `4`), short password (`1` char), empty search queries, and expired card dates.
- **Decision Table:** Used in `03-cart-and-checkout.md` to cover combinations of user login state, cart state (empty vs. non-empty), and payment field validity.
- **State Transition:** Used for account states (`Not registered -> Active -> Logged out -> Deleted -> Login attempt`) and cart persistence (`Guest cart -> Login/Signup -> Order placed -> Empty cart`).
- **Exploratory testing:** Free exploration across all pages with Chrome DevTools (`Network` and `Console`) open to spot unexpected UI glitches, ad overlays, or failed requests.

## 4. Browsers and test environments

All testing is done manually on Windows 10 Home 22H2 against `https://automationexercise.com/`.

### Desktop browsers
- **Google Chrome 158.0.8127.37 (64-bit):** Full execution of all checklist items and test cases, DevTools inspection (`Network`, `Console`), and mobile viewport checks.
- **Mozilla Firefox (latest):** Cross-browser smoke checks and main purchase flow (`Products -> Cart -> Checkout -> Payment -> Invoice`), plus Contact Us file upload and JS alert check.
- **Microsoft Edge (latest):** Cross-browser smoke checks, main purchase flow, invoice download, and footer subscription.

### Screen sizes (Chrome DevTools Device Mode)
- `1920 x 1080` (Desktop): Full grid, sidebar, banners.
- `1366 x 768` (Laptop): Header menu fit, product cards, cart table.
- `390 x 844` / `375 x 667` (Mobile): Hamburger menu, horizontal scroll (`overflow-x`), and making sure ads or sticky blocks don't cover `Add to cart` or `Proceed To Checkout`.

### API testing
- **Tool:** Postman Desktop
- **Scope:** All 14 endpoints listed on `/api_list` (positive and negative scenarios, checking `multipart/form-data` parameters where required).

## 5. Entry and exit criteria

### Entry criteria
- Risk analysis (`01-product-and-risk-analysis.md`) is ready.
- Target website and `/api_list` are online and accessible.
- Checklist and test cases are prepared.

### Exit criteria
- All checklist items and test cases have a recorded status (`Pass`, `Fail`, or `Blocked`).
- All 14 `/api_list` requests are tested in Postman and exported with an API test report.
- All found defects are logged in `bug-reports/` with reproduction steps, Severity/Priority, and DevTools or screenshot proof.
- A short summary report (`docs/03-test-summary-report.md`) is completed with final numbers.

## 6. Bug severity and priority rules

### Severity (how badly it breaks the site)
- **Critical:** Main store flow is completely blocked (cannot register, add to cart, checkout, pay, or download invoice) with no workaround.
- **High:** Major feature fails or shows wrong data (wrong cart total, guest cart lost after login, API contract mismatch) with a hard workaround.
- **Medium:** Non-blocking bug or missing validation where a user can still continue (unclear error message, minor filter issue).
- **Low:** Cosmetic issue (spacing, alignment, typo, minor console warning).

### Priority (how fast it should be fixed)
- **P1:** Fix immediately (blocks orders, payments, or registration).
- **P2:** Fix in current release (hurts trust, catalog browsing, or conversion).
- **P3:** Fix in next sprint (moderate UX or validation issue).
- **P4:** Fix later when there is capacity (minor visual polish).

## 7. Project files and status

| File | Purpose | Status |
| :--- | :--- | :--- |
| `docs/01-product-and-risk-analysis.md` | Product overview, scope, risk matrix | Done |
| `docs/02-test-plan.md` | Test strategy, browsers, criteria, bug rules | Done |
| `checklists/functional-and-ui-checklist.md` | Cross-browser & responsive checklist | Ready to run |
| `test-cases/01..04-*.md` | Detailed test cases for 4 store modules | Ready to run |
| `bug-reports/` | Real defects found during testing + screenshots | Pending |
| `api-testing/` | Postman collection, environment, and API report | Pending |
| `docs/03-test-summary-report.md` | Final metrics and test summary | Pending |
