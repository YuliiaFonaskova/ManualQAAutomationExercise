# BUG-008: Payment form accepts arbitrary letters in Card Number, CVC, and Expiration fields

- **Module:** Checkout & Payment (`CART-006`, `CART-09`)
- **Severity:** Medium (empty fields are blocked, but card number, CVC, and expiry fields perform no numeric or date validation)
- **Priority:** P2 (accepts invalid payment data and confirms the order)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/payment`
- **Status:** Open

## Preconditions
- User is logged in with items in the cart and has proceeded from `/checkout` (`Place Order`) to `/payment`.

## Steps to Reproduce
1. On `/payment`, enter arbitrary letters in every field:
   - `Name on Card`: `gtggfgfg`
   - `Card Number`: `gfgfgfgf`
   - `CVC`: `gfgfgf`
   - `Expiration` month & year: `gfgfgf` / `gfgfgfgf`
2. Click `Pay and Confirm Order`.

## Expected Result
- `Card Number` should accept only valid digits (13-19 digits), `CVC` should require 3-4 digits, and `Expiration` should require a valid month (`01`-`12`) and non-past 4-digit year. Entering letters should be blocked with clear validation errors.

## Actual Result
- All letter inputs are accepted without validation errors. Clicking `Pay and Confirm Order` shows `"Your order has been placed successfully!"`, confirms the order, clears the cart, and generates the invoice.

## Evidence
- **Screenshot:**

![Payment form confirming order with letters in card fields](./screenshots/BUG-008-payment-accepts-letters.png)
