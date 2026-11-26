# Test Cases — Shopping Cart, Checkout, Payment & Invoice

**Module:** Shopping Cart, Quantity & Totals, Guest vs. Authenticated Checkout, Mock Payment, Invoice Download  
**Base URL:** `https://automationexercise.com`  
**Applied Techniques:** Decision Table Testing, Boundary Value Analysis (BVA), Equivalence Partitioning (EP), State Transition Testing  

---

## Decision Table — Checkout & Payment Gate

| Condition / Rule | R1 | R2 | R3 | R4 |
| :--- | :---: | :---: | :---: | :---: |
| **User Authenticated?** | No (Guest) | Yes | Yes | Yes |
| **Cart Non-Empty?** | Yes | No | Yes | Yes |
| **Payment Fields Valid?** | N/A | N/A | No (Empty/Invalid) | Yes |
| **Expected Outcome** | Checkout modal prompts `Register / Login` | `Proceed To Checkout` unavailable (empty cart prompt) | Payment blocked by validation; order not placed | Order confirmed, cart cleared, invoice downloadable |

---

### TC-CART-001: Add Multiple Products & Verify Line Totals
- **Technique:** Functional & Arithmetic Verification
- **Priority:** Critical
- **Status:** Not Executed
- **Preconditions:** Cart is empty; user is on `/products`.
- **Steps:**
  1. Hover over Product 1 (`Blue Top`, e.g., `Rs. 500`) and click `Add to cart`.
  2. Click `Continue Shopping` in the confirmation modal.
  3. Hover over Product 2 (`Men Tshirt`, e.g., `Rs. 400`) and click `Add to cart`.
  4. Click `View Cart`.
- **Expected Result:**
  - Both items appear in `/view_cart` with Quantity `1` each.
  - Unit `Price`, `Quantity`, and `Total` (`Price × Quantity`) match for every row.

---

### TC-CART-002: Verify Custom Quantity & BVA on Product Detail Page
- **Technique:** Boundary Value Analysis (`-1`, `0`, `1`, `4`)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** Cart is empty; user opens `/product_details/1`.
- **Steps:**
  1. Set `Quantity` to `4` and click `Add to cart` → `View Cart`. Verify quantity = `4` and `Total = 4 × unit price`.
  2. Clear cart, return to `/product_details/1`, test `Quantity = 0` and click `Add to cart`.
  3. Test `Quantity = -1` and click `Add to cart`.
  4. Test non-numeric input (`"abc"`) in `Quantity`.
- **Expected Result:**
  - `Quantity = 4` adds 4 units accurately.
  - `0`, `-1`, and `"abc"` must be blocked or rejected by validation without adding zero/negative items or producing negative totals in the cart (log defect if negative/zero quantities are accepted).

---

### TC-CART-003: Adding Same Product Twice Increments Quantity
- **Technique:** State Transition / Aggregation
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** Cart is empty.
- **Steps:**
  1. Add Product 1 (`quantity = 1`) from `/products` → `Continue Shopping`.
  2. Add the same Product 1 again → `View Cart`.
- **Expected Result:**
  - Cart displays a single consolidated row for Product 1 with `Quantity = 2` and `Total = 2 × unit price` (not duplicated as two separate rows with quantity 1).

---

### TC-CART-004: Remove Product from Cart & Verify Empty State
- **Technique:** State Transition (`Non-Empty Cart → Empty Cart`)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** Cart contains at least 1 item; user is on `/view_cart`.
- **Steps:**
  1. Click the `X` delete button on the product row.
  2. Refresh `/view_cart` (`F5`).
- **Expected Result:**
  - Product row is removed immediately.
  - Empty cart prompt (`"Cart is empty! Click here to buy products."`) is displayed and remains empty after refresh.

---

### TC-CART-005: Guest Checkout Flow — Register While Checkout & Cart Persistence (Rule R1 → R4)
- **Technique:** Decision Table (Rule R1) & State Transition
- **Priority:** Critical
- **Status:** Not Executed
- **Preconditions:** User is logged out (Guest); cart has 1+ items.
- **Steps:**
  1. On `/view_cart`, click `Proceed To Checkout`.
  2. Verify the `Checkout` modal prompts `Register / Login`.
  3. Click `Register / Login`, complete new account signup, and verify `Logged in as <Name>`.
  4. Click `Cart` in the header.
  5. Click `Proceed To Checkout`.
- **Expected Result:**
  - Cart items added before registration are still present after completing registration.
  - Clicking `Proceed To Checkout` navigates to `/checkout` showing Delivery Address, Billing Address (matching registration data), and Order Review table.

---

### TC-CART-006: Place Order, Payment Validation & Download Invoice (Rules R3 & R4)
- **Technique:** Decision Table (R3, R4) & Equivalence Partitioning
- **Priority:** Critical
- **Status:** Not Executed
- **Preconditions:** User is logged in, has 1+ items in cart, and is on `/checkout`.
- **Steps:**
  1. Enter order comment (e.g., `"Deliver between 10:00 and 14:00"`) and click `Place Order`.
  2. On `/payment`, click `Pay and Confirm Order` with all card fields empty (Rule R3).
  3. Test invalid/boundary values: letters in `Card Number` / `CVC`, expired month/year (`01` / `2020`), and observe behavior.
  4. Enter valid mock card details (`Name on Card`: `Yuliia QA`, `Card Number`: `4111111111111111`, `CVC`: `311`, `Expiration`: `12` / `2028`) and click `Pay and Confirm Order` (Rule R4).
  5. On order confirmation page, click `Download Invoice`.
  6. Navigate to `/view_cart` to verify cart state post-purchase.
- **Expected Result:**
  - Step 2 blocks submission for missing required fields.
  - Step 3 findings (if weak validation allows letters or past expiry) are recorded for bug reporting.
  - Step 4 displays `"Congratulations! Your order has been confirmed!"`.
  - Step 5 downloads a non-empty `.txt` invoice file containing customer name and total amount.
  - Step 6 confirms the cart is cleared after order completion.
