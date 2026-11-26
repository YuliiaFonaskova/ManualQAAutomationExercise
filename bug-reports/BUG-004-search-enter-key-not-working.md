# BUG-004: Pressing Enter in the search box does not trigger product search

- **Module:** Catalog & Search (`CAT-04`)
- **Severity:** Medium (keyboard submission does not work; users have to click the search icon button manually)
- **Priority:** P3 (common e-commerce UX and keyboard accessibility issue, though a mouse-click workaround exists)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/products`
- **Status:** Open

## Preconditions
- User is on `https://automationexercise.com/products`.

## Steps to Reproduce
1. Click inside the `Search Product` input field.
2. Type a valid keyword (for example `top`).
3. Press the `Enter` key on the keyboard.

## Expected Result
- Pressing `Enter` should submit the search query and display the `SEARCHED PRODUCTS` results, matching the behavior of clicking the search icon button.

## Actual Result
- Pressing `Enter` does nothing; the page does not reload or filter products. Search only runs when clicking the magnifying-glass button next to the input field.
