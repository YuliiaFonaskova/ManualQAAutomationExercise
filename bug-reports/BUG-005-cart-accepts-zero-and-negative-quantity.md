# BUG-005: Cart and checkout accept 0 and negative product quantities, resulting in Rs. 0 and negative totals

- **Module:** Shopping Cart & Checkout (`CART-002`, `CART-05`)
- **Severity:** Critical (breaks core e-commerce pricing and allows checking out with a negative `Total Amount`)
- **Priority:** P1 (urgent business-logic bug with direct financial impact)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/product_details/1` -> `/view_cart` -> `/checkout`
- **Status:** Open

## Preconditions
- User is logged in and cart is empty.

## Steps to Reproduce
1. Open `/product_details/1` (`Blue Top`, `Rs. 500`).
2. Enter `0` in the `Quantity` field and click `Add to cart` -> `View Cart`.
3. Remove the item (`X`), return to `/product_details/1`, enter `-1` in `Quantity`, and click `Add to cart` -> `View Cart`.
4. Click `Proceed To Checkout`.

## Expected Result
- Entering `0` or a negative number (`-1`) in `Quantity` must be blocked by validation (minimum allowed quantity should be `1`).
- The cart and checkout pages must never show `0` or negative line totals / `Total Amount`.

## Actual Result
- `Quantity = 0` is added to the cart with `Total: Rs. 0`.
- `Quantity = -1` is added to the cart with `Total: Rs. -500`.
- Clicking `Proceed To Checkout` lets the user reach `/checkout` (`Review Your Order`) with `Quantity: -1` and `Total Amount: Rs. -500`.

## Evidence
- **Cart with quantity `0` (`Rs. 0`):**

![Cart showing quantity 0 and Rs. 0 total](./screenshots/BUG-005-cart-zero-quantity.png)

- **Cart with quantity `-1` (`Rs. -500`):**

![Cart showing quantity -1 and Rs. -500 total](./screenshots/BUG-005-cart-negative-quantity.png)

- **Checkout page with `Total Amount: Rs. -500`:**

![Checkout Review Your Order showing Total Amount Rs. -500](./screenshots/BUG-005-checkout-negative-total.png)
