# Test Cases: Catalog, Filters, Search & Reviews

Module: Products Catalog, Categories, Brands, Search, Product Page, Reviews  
URL: `https://automationexercise.com/products`

### CAT-001: Browse all products and check product cards
Priority: High | Status: Not executed  
Precondition: User is on the home page `/`.

**Steps:**
1. Click `Products` in the top navigation bar.
2. Check the `ALL PRODUCTS` heading, product cards, images, prices, and DevTools `Network`/`Console`.

Expected: Opens `/products`. Product cards load with visible images (no `404` errors in Network), product name, price (`Rs. ...`), `Add to cart` button, and `View Product` link.

### CAT-002: Filter products by category and subcategory [EP]
Priority: High | Status: Not executed  
Precondition: User is on `/` or `/products`.

**Steps:**
1. In the left `Category` sidebar, click `Women`, then click `Dress`.
2. Check the page heading and shown products.
3. Click `Men`, then click `Tshirts` and check the updated list.

Expected: Selecting `Women` > `Dress` opens `/category_products/...` with heading `WOMEN - DRESS PRODUCTS` and shows only dresses. Selecting `Men` > `Tshirts` updates the heading to `MEN - TSHIRTS PRODUCTS` and filters the grid accordingly.

### CAT-003: Filter by brand and compare card count with sidebar number
Priority: Medium | Status: Not executed  
Precondition: User is on `/products`.

**Steps:**
1. In the left `Brands` list, note the number in brackets next to a brand (for example `Polo (6)`).
2. Click that brand link.
3. Count how many product cards actually appear on `/brand_products/<Brand>`.

Expected: Heading updates to `BRAND - <BRAND NAME> PRODUCTS`, and the number of shown cards matches the count in the sidebar (if they don't match, log it as a bug).

### CAT-004: Search products with valid keywords [EP]
Priority: High | Status: Not executed  
Precondition: User is on `/products`.  
Test data: `"Top"`, `"top"`, `"Blue"`

**Steps:**
1. Type `"Top"` into `Search Product` and click the search button.
2. Check the `SEARCHED PRODUCTS` heading and results.
3. Repeat with lowercase `"top"` and partial word `"Blue"`.

Expected: Shown products match the search keyword. Uppercase and lowercase queries return the same items, and partial words find matching titles.

### CAT-005: Search with empty input, unknown word, and special characters [BVA / Negative]
Priority: Medium | Status: Not executed  
Precondition: User is on `/products`.  
Test data: `""` (empty), `"   "` (spaces), `"NonExistentProductXYZ999"`, `"<script>alert(1)</script>"`

**Steps:**
1. Click search with an empty field (and with spaces only).
2. Search for `"NonExistentProductXYZ999"`.
3. Search for `"<script>alert(1)</script>"`.

Expected: No HTTP `500` errors or broken page layout. Empty/unknown queries show either a clean empty state or the full list, and `<script>` tags are treated as plain text (no popup alert / XSS).

### CAT-006: Check product detail page attributes
Priority: High | Status: Not executed  
Precondition: User is on `/products`.

**Steps:**
1. Click `View Product` on any product card.
2. Check the `/product_details/{id}` page.

Expected: Product name, category, price, `Availability`, `Condition`, `Brand`, `Quantity` input, `Add to cart` button, and `Write Your Review` section are all visible with no missing or broken values.

### CAT-007: Submit a product review (valid and invalid inputs) [EP]
Priority: Low | Status: Not executed  
Precondition: User is on `/product_details/1`.

**Steps:**
1. In `Write Your Review`, leave all fields empty and click `Submit`.
2. Enter an invalid email (`not-an-email`) with a name and review text, then click `Submit`.
3. Enter valid Name (`Yuliia`), Email (`yuliia.review@example.com`), and Review text (`"Good quality fabric."`), then click `Submit`.

Expected: Steps 1 and 2 block submission with validation prompts. Step 3 shows `Thank you for your review.`.
