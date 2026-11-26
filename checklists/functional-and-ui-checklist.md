# Functional, Cross-Browser and Responsive Checklist

Target site: `https://automationexercise.com/`  
Status marks: `[ ]` Pending | `[P]` Pass | `[F]` Fail | `[B]` Blocked

## 1. Home and Navigation

| ID | What to check | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **NAV-01** | Home page loads with HTTP 200 and no blocking JS errors in `Console` | [ ] | [ ] | [ ] | |
| **NAV-02** | Clicking the header logo returns to `/` from any page | [ ] | [ ] | [ ] | |
| **NAV-03** | All top menu links (`Home`, `Products`, `Cart`, `Signup / Login`, `Test Cases`, `API Testing`, `Contact us`) open the right pages | [ ] | [ ] | [ ] | |
| **NAV-04** | Currently open menu tab is highlighted | [ ] | [ ] | [ ] | |
| **NAV-05** | Top hero slider arrows and dots switch slides properly | [ ] | [ ] | [ ] | |
| **NAV-06** | `Scroll Up` arrow button at the bottom-right scrolls back to the top | [ ] | [ ] | [ ] | |
| **NAV-07** | `Recommended Items` slider at the bottom scrolls and `Add to cart` works there | [ ] | [ ] | [ ] | |

## 2. Registration, Login and Account

| ID | What to check | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **AUTH-01** | Initial signup accepts valid `Name` and new `Email`, and opens the full registration form | [ ] | [ ] | [ ] | |
| **AUTH-02** | Signup blocks an already registered email with `Email Address already exist!` | [ ] | [ ] | [ ] | |
| **AUTH-03** | Required vs. optional fields are handled correctly on the registration form | [ ] | [ ] | [ ] | |
| **AUTH-04** | Valid registration shows `ACCOUNT CREATED!` and logs the user in (`Logged in as <name>`) | [ ] | [ ] | [ ] | |
| **AUTH-05** | Login with valid credentials works and updates the header (`Logout`, `Delete Account`) | [ ] | [ ] | [ ] | |
| **AUTH-06** | Login with wrong email or password shows `Your email or password is incorrect!` | [ ] | [ ] | [ ] | |
| **AUTH-07** | `Logout` ends the session and redirects to `/login` | [ ] | [ ] | [ ] | |
| **AUTH-08** | `Delete Account` shows `ACCOUNT DELETED!` and blocks logging back in with those credentials | [ ] | [ ] | [ ] | |

## 3. Catalog, Filters, Search and Product Details

| ID | What to check | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CAT-01** | `/products` loads all cards with image, price (`Rs. ...`), name, `Add to cart`, and `View Product` | [ ] | [ ] | [ ] | |
| **CAT-02** | Left sidebar `Category` menu (`Women`, `Men`, `Kids`) expands and filters by subcategory | [ ] | [ ] | [ ] | |
| **CAT-03** | Left sidebar `Brands` list shows counts and matches the number of items displayed | [ ] | [ ] | [ ] | |
| **CAT-04** | Search finds relevant items for normal, lowercase, and partial keywords | [ ] | [ ] | [ ] | |
| **CAT-05** | Search handles empty input, spaces, unknown words, and special characters without crashing | [ ] | [ ] | [ ] | |
| **CAT-06** | `/product_details/{id}` shows Name, Category, Price, Availability, Condition, and Brand | [ ] | [ ] | [ ] | |
| **CAT-07** | `Write Your Review` validates empty/bad inputs and shows `Thank you for your review.` when valid | [ ] | [ ] | [ ] | |

## 4. Cart, Checkout, Payment and Invoice

| ID | What to check | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **CART-01** | Empty `/view_cart` page shows an empty cart message and a working link back to `/products` | [ ] | [ ] | [ ] | |
| **CART-02** | `Add to cart` popup gives working `Continue Shopping` and `View Cart` options | [ ] | [ ] | [ ] | |
| **CART-03** | Adding the same product twice increases quantity and updates row `Total` | [ ] | [ ] | [ ] | |
| **CART-04** | Changing quantity on the product page (e.g. `4`) carries the exact quantity and total into Cart | [ ] | [ ] | [ ] | |
| **CART-05** | Invalid quantities (`0`, `-1`, letters) are blocked or handled safely | [ ] | [ ] | [ ] | |
| **CART-06** | Clicking `X` deletes the item from Cart and updates total / empty state | [ ] | [ ] | [ ] | |
| **CART-07** | Items added as a guest stay in the cart after registering or logging in during checkout | [ ] | [ ] | [ ] | |
| **CART-08** | `/checkout` shows Delivery and Billing addresses matching the profile plus accurate order totals | [ ] | [ ] | [ ] | |
| **CART-09** | Payment form validates card fields (`Name on Card`, `Card Number`, `CVC`, `Expiration`) | [ ] | [ ] | [ ] | |
| **CART-10** | `Pay and Confirm Order` shows `Congratulations! Your order has been confirmed!` and clears the cart | [ ] | [ ] | [ ] | |
| **CART-11** | `Download Invoice` saves a non-empty file with the order details | [ ] | [ ] | [ ] | |

## 5. Contact Us and Newsletter

| ID | What to check | Chrome | Firefox | Edge | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **FORM-01** | `/contact_us` submits form with a file attachment, handles the browser JS popup, and shows success text | [ ] | [ ] | [ ] | |
| **FORM-02** | `/contact_us` validates required email and handles empty/invalid inputs | [ ] | [ ] | [ ] | |
| **FORM-03** | Footer `Subscription` works with a valid email on both Home and Cart pages (`You have been successfully subscribed!`) | [ ] | [ ] | [ ] | |
| **FORM-04** | Footer `Subscription` blocks invalid email formats | [ ] | [ ] | [ ] | |

## 6. Screen Sizes and Layout (Chrome DevTools Device Mode)

| ID | Screen size | What to check | Status | Notes |
| :--- | :--- | :--- | :---: | :--- |
| **RWD-01** | `1920 x 1080` | No broken images, overlapping banners, or crooked product cards | [ ] | |
| **RWD-02** | `1366 x 768` | Header menu fits cleanly; checkout buttons are easy to see and click | [ ] | |
| **RWD-03** | `390 x 844` (Mobile) | No horizontal page scroll on Home, Products, Product Details, Cart, and Checkout | [ ] | |
| **RWD-04** | `390 x 844` (Mobile) | Mobile menu (hamburger icon) opens and closes properly | [ ] | |
| **RWD-05** | `390 x 844` (Mobile) | Ads or sticky blocks do not cover `Add to cart`, `Proceed To Checkout`, or `Pay` buttons | [ ] | |
