# BUG-006: Missing upper limit on Quantity causes 500 Internal Server Error and silent UI failure

- **Module:** Product Details & Shopping Cart (`CART-002`, `CART-05`)
- **Severity:** High (unhandled backend `500` crash on large numeric input, and UI fails silently with no error message)
- **Priority:** P2 (needs input `max` validation on both frontend and backend plus proper error feedback)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/product_details/1`
- **Status:** Open

## Preconditions
- User is on `/product_details/1` (`Blue Top`, `Rs. 500`) with Chrome DevTools (`Network` and `Console`) open.

## Steps to Reproduce
1. Enter `114564986478449684` (18 digits) into `Quantity` and click `Add to cart` -> `View Cart`.
2. Return to `/product_details/1`, enter `14156145448489498489484684568456849874984968498749864968749849685416` (66 digits) into `Quantity`, and click `Add to cart`.
3. Inspect the UI and Chrome DevTools (`Network` and `Console`).

## Expected Result
- The `Quantity` input should enforce a reasonable maximum limit and show a clear validation message for oversized values instead of sending unbounded numbers to the server.

## Actual Result
- The 18-digit number (`114564986478449684`) is accepted into the cart, producing `Total: Rs. 57282493239224842000`.
- The 66-digit number causes `GET /add_to_cart/1?quantity=...` to fail with `500 (Internal Server Error)`. On screen, nothing happens and no error message is shown to the user.

## DevTools Evidence
- **Network:** `GET https://automationexercise.com/add_to_cart/1?quantity=1415614544848949848948468456845684...` -> Status `500` (`xhr`, `jquery.js:6`)
- **Console:**
```text
Failed to load resource: the server responded with a status of 500 ()
GET https://automationexercise.com/add_to_cart/1?quantity=1415614... 500 (Internal Server Error)
```
- **Cart accepting unrealistic 18-digit quantity:**

![Cart accepting 18-digit quantity](./screenshots/BUG-006-cart-huge-quantity-accepted.png)

- **DevTools Network and Console showing 500 Internal Server Error for 66-digit quantity:**

![DevTools Network and Console 500 error](./screenshots/BUG-006-500-error-devtools.jpg)
