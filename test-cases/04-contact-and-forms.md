# Test Cases — Contact Us & Newsletter Subscription

**Module:** Customer Support (`/contact_us`) & Footer Subscription  
**Base URL:** `https://automationexercise.com`  
**Applied Techniques:** Equivalence Partitioning (EP), Boundary Value Analysis (BVA)  

---

### TC-FORM-001: Contact Us Form Submission with File Attachment (Happy Path)
- **Technique:** Equivalence Partitioning (Valid Partition)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User has a small valid test file prepared locally (e.g., `sample.txt` or `.png` < 1 MB).
- **Test Data:** Name: `Yuliia QA`, Email: `yuliia.contact@example.com`, Subject: `Order Inquiry`, Message: `Testing contact form with attachment.`
- **Steps:**
  1. Navigate to `/contact_us` and verify `GET IN TOUCH` heading is visible.
  2. Fill `Name`, `Email`, `Subject`, and `Message`.
  3. Click `Choose File` and attach `sample.txt`.
  4. Click `Submit`.
  5. Confirm the browser JavaScript alert/confirm dialog (`OK`).
- **Expected Result:**
  - Success alert `"Success! Your details have been submitted successfully."` is displayed.
  - Clicking `Home` button navigates cleanly back to `/`.

---

### TC-FORM-002: Contact Us — Cancel Browser Confirmation Dialog & Required Field Validation
- **Technique:** Negative EP & State Transition
- **Priority:** Medium
- **Status:** Not Executed
- **Preconditions:** User is on `/contact_us`.
- **Steps:**
  1. Leave `Email` empty and click `Submit` → observe validation.
  2. Enter invalid email (`invalid-email@`) and click `Submit` → observe validation.
  3. Fill valid required fields, click `Submit`, and click `Cancel` on the JS confirmation popup.
- **Expected Result:**
  - Steps 1–2 block submission on invalid/missing required `Email`.
  - Step 3 (`Cancel` on JS confirm) aborts form submission and does NOT display the success message.

---

### TC-FORM-003: Contact Us — Missing Optional Fields & File Type Edge Cases
- **Technique:** Boundary Value Analysis / Negative EP
- **Priority:** Low
- **Status:** Not Executed
- **Preconditions:** User is on `/contact_us`.
- **Steps:**
  1. Submit form with only `Email` populated (no `Name`, `Subject`, `Message`, or file) to verify which fields are strictly mandatory.
  2. Attempt to attach an unusual/large file (e.g., `.pdf` or `.exe` / empty `0 KB` file) and inspect `Network` request in Chrome DevTools.
- **Expected Result:**
  - Mandatory fields are clearly communicated; unexpected server `500` errors or unhandled file rejections are documented as defects if observed.

---

### TC-FORM-004: Newsletter Subscription — Valid & Invalid Email (Home & Cart Pages)
- **Technique:** Equivalence Partitioning (Valid vs. Invalid Email Formats)
- **Priority:** Medium
- **Status:** Not Executed
- **Preconditions:** User is on `/` (and repeated on `/view_cart`).
- **Test Data:**
  - Valid: `yuliia.news@example.com`
  - Invalid: `""` (empty), `"plainaddress"`, `"user@.com"`
- **Steps:**
  1. Scroll down to `SUBSCRIPTION` in the footer.
  2. Test each invalid email value and click the subscribe arrow button.
  3. Enter valid email `yuliia.news@example.com` and click the subscribe arrow button.
  4. Repeat steps 1–3 on `/view_cart`.
- **Expected Result:**
  - Invalid emails are rejected by browser/form validation without showing a success message.
  - Valid email displays `"You have been successfully subscribed!"` on both `/` and `/view_cart`.
