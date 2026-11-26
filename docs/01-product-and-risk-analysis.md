# Product & Risk Analysis — Automation Exercise

**System Under Test (SUT):**
- **Web UI:** `https://automationexercise.com/`
- **API Documentation:** `https://automationexercise.com/api_list`
- **Role / Perspective:** Manual QA Engineer with 6+ years of e-commerce operations experience (catalog management, conversion funnel optimization, order workflows).

---

## 1. Product Overview

**Automation Exercise** is a B2C apparel e-commerce storefront paired with a 14-endpoint REST API (`/api_list`). From an e-commerce product standpoint, its primary user journey revolves around **product discovery → cart management → account creation/authentication → address verification → order confirmation → post-purchase invoice retrieval**, supported by customer engagement touchpoints (product reviews, newsletter subscription, and a support contact form with file upload).

Unlike static showcase sites, this application enforces a **mandatory authentication gate at checkout** (guests can add items to the cart, but must register or log in before placing an order), making session persistence and guest-to-user cart continuity critical to funnel completion.

---

## 2. Functional Modules Map

| Module | Key Routes / Touchpoints | Core Capabilities |
| :--- | :--- | :--- |
| **Home & Navigation** | `/` | Header navigation (`Home`, `Products`, `Cart`, `Signup / Login`, `Test Cases`, `API Testing`, `Contact us`), promotional carousel, `Features Items`, `Recommended Items`, scroll-to-top anchor |
| **Authentication & Account** | `/login`, `/signup`, `/account_created`, `/delete_account` | Login, new user signup (name + email), full registration profile (title, password, DOB, billing/delivery address, phone), logged-in session indicator, logout, account deletion |
| **Catalog, Filtering & Search** | `/products`, `/category_products/*`, `/brand_products/*` | Full catalog listing, keyword search (`search_product`), sidebar Category accordion (`Women`, `Men`, `Kids` with subcategories), sidebar `Brands` filter |
| **Product Details & Reviews** | `/product_details/{id}` | Product metadata (name, category, price, availability, condition, brand), custom quantity input, `Add to cart`, `Write Your Review` form (name, email, review) |
| **Shopping Cart** | `/view_cart` | Line-item summary (image, name, unit price, quantity, line total), item removal (`X`), empty-cart state CTA, `Proceed To Checkout`, guest auth modal (`Register / Login`) |
| **Checkout, Payment & Invoice** | `/checkout`, `/payment`, `/payment_done/*` | Delivery & billing address display, order review table, order comment textarea, mock payment form (`Name on Card`, `Card Number`, `CVC`, `Expiration`), order confirmation, `Download Invoice` |
| **Customer Support & Marketing** | `/contact_us`, Footer | `Get In Touch` form (name, email, subject, message, file attachment, JS confirmation dialog), footer email newsletter subscription across pages |
| **REST API** | `/api/*` (14 documented cases in `/api_list`) | Read products/brands, search products, verify login, create/update/delete account, fetch user details by email, plus negative method/parameter checks |

---

## 3. Core E-Commerce Business Flows

1. **Purchase Funnel — Guest to Registered Checkout:**
   `Browse Catalog` → `Add to Cart` → `Proceed To Checkout` → `Register / Login Modal` → `Complete Registration` → `Return to Cart` → `Verify Addresses & Order` → `Pay & Confirm Order` → `Download Invoice`.
   *Critical e-commerce expectation:* Items added as a guest must remain intact in the cart after registration/login, without forcing the customer to re-shop.
2. **Purchase Funnel — Returning Customer:**
   `Login` → `Search / Filter Products` → `Adjust Quantity on Product Detail Page` → `Add to Cart` → `Checkout & Payment` → `Download Invoice`.
3. **Catalog Discovery & Conversion Touchpoints:**
   Users locate products via keyword search, Category tree, Brand filters, or `Recommended Items`, inspect product attributes, and submit reviews.
4. **Customer Retention & Support:**
   Newsletter subscription in page footers and support ticket submission with attachment on `/contact_us`.

---

## 4. Testing Scope

### In-Scope
- **Functional UI Testing:** End-to-end validation of Authentication, Catalog/Search/Filters, Product Details & Reviews, Cart, Checkout/Payment/Invoice, Contact Us, and Newsletter Subscription.
- **Test Design Coverage:** Formal application of **Equivalence Partitioning (EP)**, **Boundary Value Analysis (BVA)**, **Decision Tables**, and **State Transition** testing on key inputs and workflows.
- **Cross-Browser & Responsive Web Checks:** Layout integrity, navigation usability, and checkout/cart accessibility across Desktop (e.g., `1920x1080`, `1366x768`) and Mobile viewports (`390x844` / `375x667` via Chrome DevTools).
- **Client-Side Diagnostics (Chrome DevTools):** Inspecting `Network` requests/responses, HTTP status codes, form payloads, and `Console` errors during exploratory and scripted runs.
- **API Testing (Postman):** Full coverage of the 14 scenarios documented in `/api_list`, including positive flows, missing parameters, unsupported HTTP methods, response payload validation, and HTTP status code vs. JSON `responseCode` verification.

### Out-of-Scope
- **Automated Test Scripts / Frameworks:** Per repository scope, 100% manual QA artifacts only (no Selenium/Playwright/Cypress code).
- **Third-Party Advertising & External Links:** Content, rendering, and click-through behavior of third-party ad scripts (e.g., Google Ads) and external links (e.g., YouTube tutorials), except where ad overlays physically obstruct SUT UI elements.
- **Real Payment Processing & PCI Compliance:** The payment step is a mock form with no live payment gateway, 3D-Secure, or real financial transactions.
- **Performance, Load & Security Penetration Testing:** Stress testing, DDoS resilience, and formal OWASP penetration testing (only basic input validation / negative boundary checks are included).
- **Email Delivery Verification:** Verification of actual inbox delivery for newsletter subscriptions, contact inquiries, or order emails (since no real SMTP inbox integration is exposed).

---

## 5. Product & Business Risk Matrix

Risks are evaluated using **Likelihood** (`Low` / `Medium` / `High`) and **Business Impact** (`Low` / `Medium` / `High`).

| Risk ID | Risk Description (E-Commerce Impact) | Likelihood | Impact | Risk Level | Testing Mitigation |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **R-01** | **Cart State Loss During Guest-to-Auth Transition:** Items added before login/registration disappear or duplicate inconsistently after authentication, causing checkout abandonment. | Medium | High | **High** | Dedicated E2E State Transition tests covering `Guest Cart → Register → Cart`, `Guest Cart → Login → Cart`, and page refresh persistence. |
| **R-02** | **Cart Quantity & Pricing Calculation Errors:** Adding multiple units from Product Details (`quantity > 1`), adding the same SKU twice, or removing items yields wrong line totals or zero/negative quantities. | Medium | High | **High** | Apply **BVA** (`0`, `-1`, `1`, large integers, non-numeric input) on quantity fields and verify unit price × quantity math in Cart and Checkout tables. |
| **R-03** | **Checkout, Payment Validation & Invoice Failure:** Weak validation on card fields (empty, non-numeric, expired dates), broken order confirmation, or missing/empty `Download Invoice` file. | High | High | **Critical** | Design **Decision Table** & **EP/BVA** test cases for checkout & payment fields; verify generated invoice file download, extension, and readable order content. |
| **R-04** | **Search & Filter Inaccuracy:** Keyword search fails on partial matches, case differences, special characters, or empty queries; Category/Brand filters show stale or mismatched items. | Medium | Medium | **Medium** | Test search with valid keywords, non-existent queries, whitespace, special characters, and cross-check Category/Brand breadcrumbs against displayed items. |
| **R-05** | **Account Registration & Duplicate Email Handling:** Poor validation on mandatory fields, duplicate email registration crashes instead of showing clear feedback, or deleted accounts remain usable. | Medium | High | **High** | Apply **EP/BVA** on registration inputs and **State Transition** tests (`Unregistered → Active → Logged Out → Deleted → Re-login attempt`). |
| **R-06** | **UI vs. API Contract & HTTP Status Discrepancies:** API endpoints returning HTTP `200 OK` for error scenarios while embedding `400`/`404`/`405` inside JSON `responseCode`, or UI forms failing silently in `Network`. | High | Medium | **High** | Validate every `/api_list` endpoint in Postman against both HTTP transport status and JSON `responseCode`, plus inspect UI `Network` payloads in DevTools. |
| **R-07** | **Form Validation & Attachment Failures (`Contact Us` / Reviews / Newsletter):** Submitting empty/invalid emails, oversized or unsupported file types in `Contact Us`, or broken JS alert handling blocks user inquiries. | Medium | Low–Medium | **Medium** | Test valid/invalid email formats (**EP**), missing required fields, multiple file types/sizes in `Contact Us`, and footer subscription across different pages. |
| **R-08** | **Third-Party Ad Overlays & Responsive Breakage:** Ad iframes, popups, or narrow mobile viewports obscure `Add to cart`, `Proceed To Checkout`, or navigation menus, blocking conversion. | High | Medium | **High** | Execute responsive checks in Chrome DevTools mobile/tablet viewports and document any obscured CTAs or horizontal overflow defects with screenshots. |

---

## 6. Assumptions & Constraints

- **Shared Public Demo Environment:** Because `automationexercise.com` is a public practice environment, catalog data and user records may be modified concurrently by other testers; therefore, tests creating/deleting accounts should use unique timestamped emails.
- **Mock Persistence:** Payment and contact submissions are simulated; validation relies on UI feedback, browser file downloads, Chrome DevTools `Network`/`Console` inspection, and `/api_list` responses rather than direct database access.
- **No Fabricated Results:** All test execution metrics, defect logs, and API anomalies documented in subsequent artifacts will strictly reflect real, verified observations.
