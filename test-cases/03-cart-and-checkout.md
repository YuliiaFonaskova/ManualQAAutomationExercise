# Test Cases: Cart, Checkout, Payment & Invoice

Module: Shopping Cart, Quantity & Totals, Checkout, Mock Payment, Invoice Download  
URL: `https://automationexercise.com/view_cart`

### Checkout rules (Decision Table)

| Condition / Rule | R1 | R2 | R3 | R4 |
| :--- | :---: | :---: | :---: | :---: |
| User logged in? | No (Guest) | Yes | Yes | Yes |
| Cart has items? | Yes | No | Yes | Yes |
| Card fields valid? | N/A | N/A | No (Empty/Invalid) | Yes |
| Expected result | Popup asks to `Register / Login` | `Proceed To Checkout` not available | Payment blocked; no order created | Order confirmed, cart cleared, invoice ready |

### CART-001: Add multiple products and check row totals
Priority: Critical | Status: Not executed  
Precondition: Cart is empty; user is on `/products`.

**Steps:**
1. Hover over the first product (e.g. `Blue Top`, `Rs. 500`) and click `Add to cart`.
2. Click `Continue Shopping` in the popup.
3. Hover over a second product (e.g. `Men Tshirt`, `Rs. 400`) and click `Add to cart`.
4. Click `View Cart`.

Expected: `/view_cart` shows both products with Quantity `1` each, and `Price x Quantity` matches the `Total` column for both rows.

### CART-002: Custom quantity and invalid boundary values [BVA]
Priority: High | Status: Not executed  
Precondition: Cart is empty; user opens `/product_details/1`.

**Steps:**
1. Change `Quantity` to `4`, click `Add to cart`, then open `View Cart`. Check quantity and total (`4 x unit price`).
2. Remove the item, return to `/product_details/1`, enter `0` in `Quantity`, and click `Add to cart`.
3. Test `-1` in `Quantity` and click `Add to cart`.
4. Try typing letters (`abc`) into `Quantity`.

Expected:
- `4` adds 4 units and multiplies the total properly.
- `0`, `-1`, and `abc` should be blocked by validation and must not add zero/negative items or create negative totals in the cart (log as a bug if accepted).

### CART-003: Adding the same product twice updates quantity [State Transition]
Priority: High | Status: Not executed  
Precondition: Cart is empty.

**Steps:**
1. Add Product 1 (`quantity = 1`) from `/products` and click `Continue Shopping`.
2. Add the exact same Product 1 again and click `View Cart`.

Expected: Cart shows one row for Product 1 with `Quantity = 2` and `Total = 2 x unit price` (not two separate rows with quantity 1).

### CART-004: Remove item from cart and check empty state [State Transition]
Priority: High | Status: Not executed  
Precondition: Cart has at least 1 item; user is on `/view_cart`.

**Steps:**
1. Click the `X` button next to the item.
2. Refresh `/view_cart` (`F5`).

Expected: Item disappears right away, `Cart is empty! Click here to buy products.` is shown, and the cart stays empty after page refresh.

### CART-005: Guest checkout: register during checkout and keep cart items [Decision Table R1 / State Transition]
Priority: Critical | Status: Not executed  
Precondition: User is logged out (guest) and has at least 1 product in the cart.

**Steps:**
1. On `/view_cart`, click `Proceed To Checkout`.
2. Check that the popup asks to `Register / Login`.
3. Click `Register / Login`, create a new account, and make sure `Logged in as <Name>` appears in the header.
4. Click `Cart` in the header.
5. Click `Proceed To Checkout`.

Expected: Items added before registration are still in the cart. Clicking `Proceed To Checkout` opens `/checkout` with the Delivery Address, Billing Address (matching registration details), and Order Review table.

### CART-006: Place order, check payment validation, and download invoice [Decision Table R3 & R4 / EP]
Priority: Critical | Status: Not executed  
Precondition: User is logged in, has items in the cart, and is on `/checkout`.

**Steps:**
1. Add a comment (for example `"Deliver after 10:00"`) and click `Place Order`.
2. On `/payment`, click `Pay and Confirm Order` with empty card fields (Rule R3).
3. Try invalid card values: letters in `Card Number` / `CVC`, and an expired date (`01` / `2020`).
4. Enter valid mock card data (`Name on Card`: `Yuliia QA`, `Card Number`: `4111111111111111`, `CVC`: `311`, `Expiration`: `12` / `2028`) and click `Pay and Confirm Order` (Rule R4).
5. On the confirmation screen, click `Download Invoice`.
6. Open `/view_cart` again.

Expected:
- Step 2 blocks submission when required fields are empty.
- Note if Step 3 allows letters or past expiration dates (report as a validation defect if so).
- Step 4 shows `Congratulations! Your order has been confirmed!`.
- Step 5 downloads a non-empty `.txt` invoice file with customer name and order total.
- Step 6 confirms the cart is empty after the order is placed.
