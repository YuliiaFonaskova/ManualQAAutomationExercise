# BUG-007: "Added!" cart modal remains open when returning via browser Back button

- **Module:** Shopping Cart & Navigation (`CART-02`)
- **Severity:** Low (the modal can be dismissed by clicking `Continue Shopping`, though it blocks the product page until closed)
- **Priority:** P4 (minor UX inconvenience during back-navigation)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/product_details/1`
- **Status:** Open

## Preconditions
- User is on `/product_details/1` (or any product page with `Add to cart`).

## Steps to Reproduce
1. Click `Add to cart`.
2. In the `"Added! Your product has been added to cart."` modal popup, click `View Cart`.
3. Once `/view_cart` loads, press the browser `Back` button.

## Expected Result
- Returning to the previous product page should show the clean page without the old `"Added!"` popup still open.

## Actual Result
- The browser navigates back to `/product_details/1`, but the `"Added!"` confirmation modal remains stuck open on screen (even overlapping the header menu) until the user clicks `Continue Shopping`.

## Evidence
- **Screenshot:**

![Stale Added modal open after pressing browser Back](./screenshots/BUG-007-stale-added-modal-on-back.jpg)
