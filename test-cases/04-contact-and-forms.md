# Test Cases: Contact Us & Newsletter

Module: Contact Us (`/contact_us`) and Footer Subscription  
URL: `https://automationexercise.com/contact_us`

### FORM-001: Submit Contact Us form with a file attachment (happy path)
Priority: High | Status: Not executed  
Precondition: Have a small test file ready on disk (e.g. `sample.txt` or a small `.png` under 1 MB).  
Test data: Name `Yuliia QA`, Email `yuliia.contact@example.com`, Subject `Order Inquiry`, Message `Testing contact form with attachment.`

**Steps:**
1. Go to `/contact_us` and check that `GET IN TOUCH` is visible.
2. Fill in `Name`, `Email`, `Subject`, and `Message`.
3. Click `Choose File` and pick `sample.txt`.
4. Click `Submit`.
5. Click `OK` on the browser confirmation popup.

Expected: Shows `Success! Your details have been submitted successfully.`. Clicking `Home` returns to `/`.

### FORM-002: Cancel browser confirmation popup and check email validation [EP / State Transition]
Priority: Medium | Status: Not executed  
Precondition: User is on `/contact_us`.

**Steps:**
1. Leave `Email` empty and click `Submit`.
2. Enter an invalid email (`invalid-email@`) and click `Submit`.
3. Fill valid fields, click `Submit`, and click `Cancel` on the browser confirmation popup.

Expected: Steps 1 and 2 block submission when Email is missing or invalid. Clicking `Cancel` in Step 3 stops the form from submitting and does not show the success banner.

### FORM-003: Submit with only Email and test unusual file types [BVA / Negative]
Priority: Low | Status: Not executed  
Precondition: User is on `/contact_us`.

**Steps:**
1. Fill only `Email` (leave `Name`, `Subject`, `Message`, and file empty) and click `Submit` to see which fields are actually required.
2. Try uploading an empty (`0 KB`) file or an unusual extension (like `.pdf` or `.exe`) while watching DevTools `Network`.

Expected: Required fields are enforced clearly, and uploading unexpected files does not cause a `500` server error (log any crash or unhandled error as a bug).

### FORM-004: Footer newsletter subscription on Home and Cart pages [EP]
Priority: Medium | Status: Not executed  
Precondition: User is on `/` (then repeat on `/view_cart`).  
Test data: Valid `yuliia.news@example.com`; invalid `""`, `"plainaddress"`, `"user@.com"`

**Steps:**
1. Scroll to `SUBSCRIPTION` in the footer.
2. Try each invalid email and click the arrow button.
3. Enter `yuliia.news@example.com` and click the arrow button.
4. Go to `/view_cart` and repeat steps 1 to 3.

Expected: Invalid emails are blocked by validation with no success message. Valid email shows `You have been successfully subscribed!` on both `/` and `/view_cart`.
