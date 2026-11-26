# BUG-003: Uneven product card heights misalign buttons and break the product grid layout

- **Module:** Catalog, Categories & Search (`CAT-02`, `CAT-04`)
- **Severity:** Medium (misaligns prices/CTAs across rows and leaves empty gaps in the search results grid)
- **Priority:** P3 (noticeably hurts storefront layout and catalog browsing)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/`
- **Status:** Open

## Preconditions
- User is on `/category_products/1` (`WOMEN - Dress PRODUCTS`), `/category_products/6` (`MEN - Jeans PRODUCTS`), or `/products` after running a search (e.g. `"top"`).

## Steps to Reproduce
1. Open `WOMEN > Dress` from the left `CATEGORY` sidebar and compare card heights in the first row (`Sleeveless Dress`, `Stylish Dress`, `Rose Pink Embroidered Maxi Dress`).
2. Also open `Products`, search for `"top"`, and scroll down to the second row of `SEARCHED PRODUCTS`.

## Expected Result
- All product cards should have uniform height (fixed image container + equal row height), keeping prices, `Add to cart`, and `View Product` aligned and placing the next row's cards starting cleanly from the first column on the left.

## Actual Result
- Cards vary in height depending on image proportions, multi-line titles, or injected ad links (such as `Browse Clothing` / `Dress products`).
- On `WOMEN > Dress`, the third card stretches downward and misaligns buttons.
- On `SEARCHED PRODUCTS` for `"top"`, the taller first card pushes the first item of the second row (`Little Girls Mr. Panda Shirt`) into the second column, leaving an empty gap in column 1.

## Evidence
- **Uneven cards on category page (`WOMEN - Dress`):**

![Uneven product card heights on Women Dress page](./screenshots/BUG-003-uneven-product-cards.jpg)

- **Broken grid with empty first column in search results (`"top"`):**

![Empty left column in search results grid](./screenshots/BUG-003-search-grid-gap.jpg)
