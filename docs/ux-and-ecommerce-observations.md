# E-Commerce UX Observations & Improvements

These are usability and conversion-flow notes collected during manual testing of `https://automationexercise.com/`. They are not functional crashes, but real e-commerce improvements I would raise with a product manager or designer.

### UX-01: Search bar is missing on Category and Brand pages
- **Where:** `/category_products/*`, `/brand_products/*`
- **Observation:** The `Search Product` input is only available on `/products` and disappears when browsing a specific category or brand (and is not in the site header).
- **E-commerce impact:** Shoppers who filter by category or brand cannot quickly start a new keyword search without going back to `Products` first.
- **Suggestion:** Keep the search bar in the global header or above the catalog across all listing pages.

### UX-02: No overall Cart Subtotal / Total Amount on `/view_cart`
- **Where:** `/view_cart`
- **Observation:** When multiple different products are in the cart, each row displays its own `Total`, but there is no combined Cart Total at the bottom of the table. `Total Amount` only appears later on `/checkout`.
- **E-commerce impact:** Shoppers want to see their full order cost before clicking `Proceed To Checkout` (especially on this site, where guests are forced to register/log in first).
- **Suggestion:** Add a `Cart Total` summary row at the bottom of `/view_cart`.

### UX-03: No "Clear Cart" button
- **Where:** `/view_cart`
- **Observation:** Items can only be deleted one by one using the `X` button on each row.
- **E-commerce impact:** If a user adds several items and wants to start over, clearing the cart takes multiple clicks and page updates.
- **Suggestion:** Add a `Clear Cart` action button above or below the cart table.

### UX-04: Quantity cannot be edited directly in the Cart table
- **Where:** `/view_cart`
- **Observation:** The `Quantity` value inside `/view_cart` is read-only (`disabled`/static button), so users cannot increase or decrease quantity in the cart.
- **E-commerce impact:** To adjust quantity (or fix a mistake), shoppers have to delete the item and go back to `/product_details/{id}` to add it again.
- **Suggestion:** Add `+` / `-` controls or an editable quantity input (`min="1"`) directly in the cart row.

### UX-05: Repeated newsletter subscription shows success again instead of "already subscribed"
- **Where:** Footer `SUBSCRIPTION` (Home, Cart)
- **Observation:** Submitting the same email address twice in the footer subscription field shows `"You have been successfully subscribed!"` every time without detecting duplicates.
- **E-commerce impact:** On a live store, users cannot tell if they are already on the mailing list or if duplicate records are being created.
- **Suggestion:** Return an informational message like `"This email is already subscribed"` for duplicate addresses.

### UX-06: Low-contrast light gray text in Subscription input
- **Where:** Footer `SUBSCRIPTION` input
- **Observation:** Text typed into the email input renders in light gray (almost identical to the placeholder color) on a white background, even when entering invalid or valid addresses.
- **E-commerce impact:** Low contrast reduces readability and makes typed text look like an unedited placeholder.
- **Suggestion:** Use dark text color (`#333` or `#000`) for user-typed values while keeping light gray only for placeholder text.
