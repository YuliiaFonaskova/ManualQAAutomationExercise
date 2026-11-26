# Product and Risk Analysis: Automation Exercise

Web store: `https://automationexercise.com/`  
API docs: `https://automationexercise.com/api_list`  

## 1. Product overview

Automation Exercise is a B2C clothing store with a 14-endpoint REST API (`/api_list`). From an e-commerce point of view, the main flow is browsing products, adding them to the cart, signing up or logging in, checking delivery details, paying, and downloading the invoice.

An important rule on this site is that guests can add items to the cart, but cannot place an order without creating an account or logging in. Because of that, keeping cart items after login/registration is critical for the purchase flow.

## 2. Main modules

| Module | URL / Location | Main features |
| :--- | :--- | :--- |
| Home & Navigation | `/` | Top menu (`Home`, `Products`, `Cart`, `Signup / Login`, `Test Cases`, `API Testing`, `Contact us`), hero slider, `Features Items`, `Recommended Items`, scroll-to-top button |
| Auth & Account | `/login`, `/signup`, `/account_created`, `/delete_account` | Login, initial signup (name + email), full registration form (title, password, DOB, address, phone), logout, delete account |
| Catalog, Filters & Search | `/products`, `/category_products/*`, `/brand_products/*` | All products grid, search bar, left sidebar categories (`Women`, `Men`, `Kids`), brand filters with item counts |
| Product Details & Reviews | `/product_details/{id}` | Name, category, price, availability, condition, brand, quantity field, `Add to cart`, review form |
| Shopping Cart | `/view_cart` | Cart table (image, name, price, quantity, row total), remove (`X`) button, empty cart message, `Proceed To Checkout`, guest `Register / Login` modal |
| Checkout, Payment & Invoice | `/checkout`, `/payment`, `/payment_done/*` | Delivery and billing addresses, order summary, comment field, mock card form (`Name on Card`, `Card Number`, `CVC`, `Expiration`), order confirmation, `Download Invoice` |
| Contact & Newsletter | `/contact_us`, Footer | `Get In Touch` form (with file upload and browser JS confirmation popup), footer email subscription |
| REST API | `/api/*` (`/api_list`) | 14 documented endpoints for products, brands, search, login check, and user account CRUD |

## 3. Main user flows

1. **Guest purchase:** Browse products, add to cart, click `Proceed To Checkout`, register or log in from the modal, return to cart, check address and order summary, pay, and download the invoice. Items added before signup must stay in the cart.
2. **Returning user purchase:** Log in first, find a product via search or filters, change quantity on the product page, add to cart, place order, and download the invoice.
3. **Catalog discovery:** Browse by category (`Women`, `Men`, `Kids`), filter by brand, search by keyword, open product details, and leave a review.
4. **Support and marketing:** Submit a Contact Us message with an attachment and subscribe to the newsletter in the footer.

## 4. Testing scope

### In scope
- Functional UI testing of registration/login, catalog, search, filters, product reviews, cart, checkout, payment, invoice download, Contact Us, and newsletter subscription.
- Test design techniques: Equivalence Partitioning (EP), Boundary Value Analysis (BVA), Decision Table, and State Transition.
- Cross-browser checks in Chrome, Firefox, and Edge, plus responsive checks in Chrome DevTools (`1920x1080`, `1366x768`, `390x844`).
- Chrome DevTools checks (`Network` requests/status codes and `Console` errors).
- Manual API testing of all 14 endpoints from `/api_list` in Postman.

### Out of scope
- Automated test scripts or frameworks (this is strictly a manual QA portfolio).
- Third-party ads (Google Ads) and external links (e.g. YouTube), except when an ad blocks or covers site buttons.
- Real bank card processing (payment on this site is only a mock form).
- Performance/load testing and penetration security testing.
- Real email inbox checks (the site does not send actual emails to real inboxes).

## 5. Risk matrix

| ID | Risk | Likelihood | Impact | Risk level | How I will test it |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **R-01** | **Guest cart lost after login/signup:** Items added as a guest disappear when the user registers during checkout. | Medium | High | High | Test guest cart to signup/login flow and page refresh persistence. |
| **R-02** | **Wrong cart quantity or totals:** Adding custom quantity, adding the same item twice, or entering `0` / `-1` breaks line totals. | Medium | High | High | Use BVA (`-1`, `0`, `1`, `4`, text) on quantity fields and verify `Price x Quantity` math. |
| **R-03** | **Checkout, payment, or invoice failure:** Card form accepts empty/invalid values, order fails, or invoice file is missing/empty. | High | High | Critical | Test checkout combinations (Decision Table), card validation, and actual downloaded `.txt` invoice content. |
| **R-04** | **Search and filter mismatches:** Search breaks on case/special characters, or brand item counts don't match displayed products. | Medium | Medium | Medium | Test valid, lowercase, empty, and special-char search queries; compare brand counts with card counts. |
| **R-05** | **Account signup or deletion bugs:** Duplicate email isn't blocked, required fields are skipped, or deleted account can still log in. | Medium | High | High | Test duplicate emails, empty mandatory fields, and full account lifecycle (`Create -> Logout -> Delete -> Login`). |
| **R-06** | **API status mismatches:** API returns HTTP `200 OK` even when JSON `responseCode` is `400`, `404`, or `405`. | High | Medium | High | Check both actual HTTP response status and JSON `responseCode` in Postman for all 14 endpoints. |
| **R-07** | **Form validation and file upload issues:** `Contact Us` breaks on JS confirm cancel, invalid email, or file attachment; newsletter accepts bad emails. | Medium | Medium | Medium | Test invalid emails (EP), cancelling the JS alert, and different file attachments in DevTools Network. |
| **R-08** | **Ad overlays or broken mobile layout:** Ads or small viewports cover `Add to cart` or `Proceed To Checkout` buttons. | High | Medium | High | Check desktop and mobile (`390x844`) layouts in Chrome DevTools and screenshot any blocked CTAs. |

## 6. Constraints and assumptions

- Because `automationexercise.com` is a shared public practice site, I will use unique timestamped emails when creating test accounts so tests don't collide with other users.
- There is no access to the backend database, so everything is verified through the browser UI, downloaded files, Chrome DevTools, and `/api_list` responses.
- All bugs, test results, and API findings added later will be strictly based on real test runs.
