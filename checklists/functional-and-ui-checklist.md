# Functional, Cross-Browser & Responsive Checklist

**Target SUT:** `https://automationexercise.com/`  
**Execution Status Legend:** `[ ]` Pending | `[P]` Pass | `[F]` Fail | `[B]` Blocked  

---

## 1. Home & Global Navigation

| ID | Check Description | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CHK-NAV-01** | Home page loads with HTTP 200 and no blocking JS errors in `Console` | [ ] | [ ] | [ ] | |
| **CHK-NAV-02** | Header logo redirects to `/` from any internal page | [ ] | [ ] | [ ] | |
| **CHK-NAV-03** | All header links (`Home`, `Products`, `Cart`, `Signup / Login`, `Test Cases`, `API Testing`, `Contact us`) navigate to expected routes | [ ] | [ ] | [ ] | |
| **CHK-NAV-04** | Active navigation item is visually highlighted | [ ] | [ ] | [ ] | |
| **CHK-NAV-05** | Hero carousel arrows/indicators switch slides smoothly | [ ] | [ ] | [ ] | |
| **CHK-NAV-06** | `Scroll Up` anchor button (bottom-right) scrolls smoothly back to top | [ ] | [ ] | [ ] | |
| **CHK-NAV-07** | `Recommended Items` carousel displays products and allows `Add to cart` | [ ] | [ ] | [ ] | |

---

## 2. Authentication & Account Management

| ID | Check Description | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CHK-AUTH-01** | New User Signup accepts valid `Name` + unique `Email` and opens `ENTER ACCOUNT INFORMATION` | [ ] | [ ] | [ ] | |
| **CHK-AUTH-02** | Signup rejects already registered email with `"Email Address already exist!"` | [ ] | [ ] | [ ] | |
| **CHK-AUTH-03** | Required vs. optional fields are enforced on the registration form | [ ] | [ ] | [ ] | |
| **CHK-AUTH-04** | Submitting valid registration displays `"ACCOUNT CREATED!"` and logs user in (`Logged in as <name>`) | [ ] | [ ] | [ ] | |
| **CHK-AUTH-05** | Login with valid email + password succeeds and updates header (`Logout`, `Delete Account`) | [ ] | [ ] | [ ] | |
| **CHK-AUTH-06** | Login with invalid credentials shows `"Your email or password is incorrect!"` | [ ] | [ ] | [ ] | |
| **CHK-AUTH-07** | `Logout` terminates authenticated session and redirects to `/login` | [ ] | [ ] | [ ] | |
| **CHK-AUTH-08** | `Delete Account` displays `"ACCOUNT DELETED!"` and prevents subsequent login with deleted credentials | [ ] | [ ] | [ ] | |

---

## 3. Product Catalog, Filtering, Search & Details

| ID | Check Description | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CHK-CAT-01** | `/products` displays full product grid with image, price (`Rs. ...`), name, `Add to cart`, and `View Product` | [ ] | [ ] | [ ] | |
| **CHK-CAT-02** | Sidebar `Category` accordion (`Women`, `Men`, `Kids`) expands and filters by subcategory | [ ] | [ ] | [ ] | |
| **CHK-CAT-03** | Sidebar `Brands` list shows counts and filters catalog to selected brand | [ ] | [ ] | [ ] | |
| **CHK-CAT-04** | Product Search returns relevant matches for valid keywords (case-insensitive / partial match) | [ ] | [ ] | [ ] | |
| **CHK-CAT-05** | Product Search handles non-existent keywords, whitespace, and special characters gracefully (no crash/500) | [ ] | [ ] | [ ] | |
| **CHK-CAT-06** | `/product_details/{id}` displays Name, Category, Price, Availability, Condition, Brand | [ ] | [ ] | [ ] | |
| **CHK-CAT-07** | `Write Your Review` form validates required fields and shows `"Thank you for your review."` on valid submit | [ ] | [ ] | [ ] | |

---

## 4. Shopping Cart, Checkout, Payment & Invoice

| ID | Check Description | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CHK-CART-01** | Empty cart page (`/view_cart`) shows empty-state prompt and working link back to `/products` | [ ] | [ ] | [ ] | |
| **CHK-CART-02** | `Add to cart` modal offers `Continue Shopping` and `View Cart` actions | [ ] | [ ] | [ ] | |
| **CHK-CART-03** | Adding the same product multiple times increments quantity & recalculates line `Total` accurately | [ ] | [ ] | [ ] | |
| **CHK-CART-04** | Adding custom quantity from Product Detail page (`quantity = 4`) reflects exact quantity & total in Cart | [ ] | [ ] | [ ] | |
| **CHK-CART-05** | Invalid quantity inputs (`0`, `-1`, non-numeric) are rejected or sanitized safely | [ ] | [ ] | [ ] | |
| **CHK-CART-06** | Clicking `X` removes item from Cart and updates total/empty state | [ ] | [ ] | [ ] | |
| **CHK-CART-07** | Cart items added as guest persist after `Register / Login` during checkout | [ ] | [ ] | [ ] | |
| **CHK-CART-08** | `/checkout` displays Delivery & Billing address matching user profile + accurate order summary | [ ] | [ ] | [ ] | |
| **CHK-CART-09** | Payment form validates card fields (`Name on Card`, `Card Number`, `CVC`, `Expiration`) | [ ] | [ ] | [ ] | |
| **CHK-CART-10** | `Pay and Confirm Order` confirms order (`"Congratulations! Your order has been confirmed!"`) and clears cart | [ ] | [ ] | [ ] | |
| **CHK-CART-11** | `Download Invoice` downloads a non-empty invoice file containing order details | [ ] | [ ] | [ ] | |

---

## 5. Contact Us & Newsletter Subscription

| ID | Check Description | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CHK-FORM-01** | `/contact_us` submits valid form + file attachment, handles browser JS `confirm/alert`, and displays success banner | [ ] | [ ] | [ ] | |
| **CHK-FORM-02** | `/contact_us` enforces required email validation and handles invalid/empty inputs gracefully | [ ] | [ ] | [ ] | |
| **CHK-FORM-03** | Footer `Subscription` accepts valid email on Home and Cart pages (`"You have been successfully subscribed!"`) | [ ] | [ ] | [ ] | |
| **CHK-FORM-04** | Footer `Subscription` blocks invalid email formats via HTML5/form validation | [ ] | [ ] | [ ] | |

---

## 6. Responsive Layout & UI Integrity Checks (Chrome DevTools Device Mode)

| ID | Viewport | Check Description | Status | Notes |
| :--- | :--- | :--- | :---: | :--- |
| **CHK-RWD-01** | `1920 × 1080` | No broken images, overlapping banners, or misaligned grid cards | [ ] | |
| **CHK-RWD-02** | `1366 × 768` | Header navigation remains single-line or clean; checkout CTAs fit comfortably | [ ] | |
| **CHK-RWD-03** | `390 × 844` (Mobile) | No horizontal scroll (`overflow-x`) on Home, Products, Product Details, Cart, Checkout | [ ] | |
| **CHK-RWD-04** | `390 × 844` (Mobile) | Responsive navbar/hamburger menu toggles and closes cleanly | [ ] | |
| **CHK-RWD-05** | `390 × 844` (Mobile) | Third-party ad banners or sticky elements do NOT obscure `Add to cart`, `Proceed To Checkout`, or `Pay` buttons | [ ] | |
