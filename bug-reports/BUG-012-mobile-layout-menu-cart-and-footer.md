# BUG-012: Mobile layout issues (no hamburger menu, clipped Cart Total/delete button, broken footer width)

- **Module:** Responsive Layout (`RWD-03`, `RWD-04`)
- **Severity:** Medium (cart totals and remove button are cut off on narrow screens; mobile header and footer look broken)
- **Priority:** P3 (hurts mobile shopping usability)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit) DevTools Device Mode (`393 x 852` iPhone 16 and `490 x 844`), Windows 10 Home 22H2
- **Status:** Open

## Preconditions
- Open Chrome DevTools (`F12`) and enable Device Toolbar (`Ctrl+Shift+M`).

## Steps to Reproduce
1. Switch to `iPhone 16` (`393 x 852`) and open `/view_cart` with an item in the cart.
2. Check the header navigation and the cart table columns (`Total` and `X`).
3. Switch to `490 x 844`, open `/contact_us`, and scroll to the footer (`SUBSCRIPTION`).

## Expected Result
- Mobile navigation should collapse cleanly into a hamburger menu (`☰`).
- Cart items on mobile should fit cleanly or display `Total` and `X` without cutting numbers in half.
- The footer background should span 100% of the page width with no white gap on the right.

## Actual Result
- On `393 x 852`, there is no hamburger menu: all 10 links stack into 3 cramped lines.
- In `/view_cart`, the `Total` value (`Rs. 8...`) is cut off and the `X` delete button is hidden off-screen behind a table horizontal scroll bar.
- On `/contact_us` at `490 x 844`, the gray footer block ends early and leaves a wide white strip on the right because the ad/content block below pushes the page width wider.

## Evidence
- **Mobile navigation & clipped Cart table (`393 x 852`):**

![Mobile cart clipping Total and header without hamburger menu](./screenshots/BUG-012-mobile-menu-and-cart.jpg)

- **Broken footer width on Contact Us (`490 x 844`):**

![Mobile Contact Us footer leaving white strip on the right](./screenshots/BUG-012-mobile-footer-width.jpg)
