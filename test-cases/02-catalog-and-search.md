# Test Cases — Catalog, Search, Filters & Product Reviews

**Module:** Product Catalog, Categories, Brands, Search, Product Details, Reviews  
**Base URL:** `https://automationexercise.com`  
**Applied Techniques:** Equivalence Partitioning (EP), Boundary Value Analysis (BVA)  

---

### TC-CAT-001: Browse All Products Page & Card Structure
- **Technique:** Functional Verification
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is on `/`.
- **Steps:**
  1. Click `Products` in the header navigation.
  2. Inspect the `ALL PRODUCTS` heading, product cards, images, prices, and DevTools `Network`/`Console`.
- **Expected Result:**
  - Page URL is `/products`.
  - Product grid loads with visible images (no broken `404` image assets), product title, price (`Rs. <amount>`), `Add to cart` hover/action button, and `View Product` link.

---

### TC-CAT-002: Filter Products by Category & Subcategory
- **Technique:** Equivalence Partitioning (Category Partitions: `Women`, `Men`, `Kids`)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is on `/` or `/products`.
- **Steps:**
  1. In the left sidebar `CATEGORY` panel, click `Women` → `Dress`.
  2. Verify the page heading and displayed items.
  3. Click `Men` → `Tshirts` and verify updated results.
- **Expected Result:**
  - Expanding a category reveals its subcategories.
  - Selecting `Women > Dress` navigates to `/category_products/...` with heading `WOMEN - DRESS PRODUCTS` and only dress items displayed.
  - Selecting `Men > Tshirts` updates heading to `MEN - TSHIRTS PRODUCTS` and updates the product grid accordingly.

---

### TC-CAT-003: Filter Products by Brand & Count Accuracy
- **Technique:** Equivalence Partitioning
- **Priority:** Medium
- **Status:** Not Executed
- **Preconditions:** User is on `/products`.
- **Steps:**
  1. In the left sidebar `BRANDS` section, note the item count shown next to a brand (e.g., `Polo (6)`).
  2. Click the brand link.
  3. Count the displayed product cards on `/brand_products/<Brand>`.
- **Expected Result:**
  - Heading updates to `BRAND - <BRAND NAME> PRODUCTS`.
  - Displayed product count matches the badge count in the sidebar (any mismatch should be logged as a catalog data/UI bug).

---

### TC-CAT-004: Search Products — Valid Keyword & Case Insensitivity
- **Technique:** Equivalence Partitioning (Valid Search Strings)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is on `/products`.
- **Test Data:** `"Top"`, `"top"`, `"Blue"` (partial match)
- **Steps:**
  1. Enter `"Top"` in the `Search Product` input and click the search icon button.
  2. Verify `SEARCHED PRODUCTS` heading and relevance of returned cards.
  3. Repeat with lowercase `"top"` and partial word `"Blue"`.
- **Expected Result:**
  - All returned product titles/categories are relevant to the query.
  - Lowercase and uppercase queries return consistent results.

---

### TC-CAT-005: Search Products — Empty, Whitespace & Non-Existent Query
- **Technique:** Boundary Value Analysis (Empty / Zero Results) & Negative EP
- **Priority:** Medium
- **Status:** Not Executed
- **Preconditions:** User is on `/products`.
- **Test Data:** `""` (empty), `"   "` (spaces), `"NonExistentProductXYZ999"`, `"<script>alert(1)</script>"`
- **Steps:**
  1. Submit an empty search query and observe behavior.
  2. Submit `"NonExistentProductXYZ999"`.
  3. Submit `"<script>alert(1)</script>"`.
- **Expected Result:**
  - Application handles empty/zero-result queries gracefully (clean empty state or full list without HTTP 500 or uncaught JS errors).
  - Script tags are escaped/rendered safely as text and do not execute XSS.

---

### TC-CAT-006: Product Detail Page Metadata Inspection
- **Technique:** Functional Verification
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is on `/products`.
- **Steps:**
  1. Click `View Product` on any item.
  2. Verify URL transitions to `/product_details/{id}`.
  3. Inspect displayed attributes: product name, category, price, `Availability`, `Condition`, `Brand`, `Quantity` input, `Add to cart` button, and `Write Your Review` section.
- **Expected Result:**
  - All product attributes are populated without placeholder text or broken layout.

---

### TC-CAT-007: Submit Product Review (Valid & Invalid Inputs)
- **Technique:** Equivalence Partitioning
- **Priority:** Low
- **Status:** Not Executed
- **Preconditions:** User is on `/product_details/1`.
- **Steps:**
  1. In `WRITE YOUR REVIEW`, leave fields empty and click `Submit`.
  2. Enter invalid email (`not-an-email`) with valid name and review text, then click `Submit`.
  3. Enter valid Name (`Yuliia`), valid Email (`yuliia.review@example.com`), and Review text (`"Great fabric quality and accurate sizing."`), then click `Submit`.
- **Expected Result:**
  - Steps 1–2 block submission via validation.
  - Step 3 displays `"Thank you for your review."` confirmation alert.
