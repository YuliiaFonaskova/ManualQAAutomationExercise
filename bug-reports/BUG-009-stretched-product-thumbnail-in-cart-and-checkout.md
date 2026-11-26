# BUG-009: Product thumbnail images are stretched and distorted in Cart and Checkout tables

- **Module:** Shopping Cart & Checkout (`CART-08`)
- **Severity:** Low (cosmetic image distortion; item name, price, and totals remain readable)
- **Priority:** P4 (visual polish issue on the cart/checkout summary table)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/view_cart` and `/checkout`
- **Status:** Open

## Preconditions
- User has added a product with non-square image proportions (for example `Madame Top For Women`) to the cart.

## Steps to Reproduce
1. Add `Madame Top For Women` to the cart.
2. Open `/view_cart` or proceed to `/checkout` (`Review Your Order`).
3. Inspect the product thumbnail in the `Item` column.

## Expected Result
- Product thumbnails should keep their original aspect ratio (using `object-fit: contain` or `cover` inside a fixed frame) without stretching or squishing the image.

## Actual Result
- The product image in the `Item` column is forced into fixed dimensions without preserving aspect ratio, making the thumbnail appear stretched/squished.

## Evidence
- **Screenshot:**

![Stretched product thumbnail in Review Your Order table](./screenshots/BUG-009-stretched-cart-thumbnail.png)
