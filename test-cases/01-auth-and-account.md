# Test Cases — Authentication & Account Management

**Module:** Signup, Registration Profile, Login, Logout, Delete Account  
**Base URL:** `https://automationexercise.com`  
**Applied Techniques:** Equivalence Partitioning (EP), Boundary Value Analysis (BVA), State Transition Testing  

---

### TC-AUTH-001: Successful New User Registration (Happy Path)
- **Technique:** Equivalence Partitioning (Valid Partition)
- **Priority:** Critical
- **Status:** Not Executed
- **Preconditions:** User is not logged in; unique unregistered email is prepared (e.g., `qa.yuliia.<timestamp>@example.com`).
- **Test Data:** Name: `Yuliia QA`, Email: `qa.yuliia.<timestamp>@example.com`, Password: `StrongPass!123`, Title: `Mrs.`, DOB: `15 / May / 1995`, Address: `123 Main St`, Country: `Canada`, State: `Ontario`, City: `Toronto`, Zipcode: `M5V 2T6`, Mobile: `+14165550199`
- **Steps:**
  1. Navigate to `/login`.
  2. In `New User Signup!`, enter `Name` and unique `Email Address`, then click `Signup`.
  3. On `/signup`, verify `Name` and `Email` are pre-filled (and `Email` is read-only).
  4. Select `Mrs.`, enter Password, select Date of Birth, check newsletter/special offers if desired.
  5. Fill all required Address Information fields and click `Create Account`.
- **Expected Result:**
  - `ACCOUNT CREATED!` heading is displayed.
  - Clicking `Continue` redirects to Home with header showing `Logged in as Yuliia QA`, `Logout`, and `Delete Account`.

---

### TC-AUTH-002: Signup Blocked for Already Registered Email
- **Technique:** Equivalence Partitioning (Invalid / Duplicate Partition)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** Account with `<existing_email>` already exists; user is logged out.
- **Steps:**
  1. Navigate to `/login`.
  2. In `New User Signup!`, enter any `Name` and `<existing_email>`.
  3. Click `Signup`.
- **Expected Result:**
  - User remains on `/login`.
  - Validation error message `"Email Address already exist!"` is visible.

---

### TC-AUTH-003: Signup Email Format Validation (EP)
- **Technique:** Equivalence Partitioning (Invalid Email Formats)
- **Priority:** Medium
- **Status:** Not Executed
- **Preconditions:** User is on `/login`.
- **Test Data:**
  - Partition A (missing `@`): `yuliia.example.com`
  - Partition B (missing domain): `yuliia@`
  - Partition C (whitespace / empty): `""` or `"   "`
- **Steps:**
  1. Enter valid `Name`.
  2. Test each invalid email partition in `Email Address` and click `Signup`.
- **Expected Result:**
  - Form submission is prevented by HTML5/client or server validation; user is not navigated to `/signup`.

---

### TC-AUTH-004: Registration Mandatory Fields & Zipcode / Phone Boundary Validation
- **Technique:** Boundary Value Analysis (BVA) & EP
- **Priority:** Medium
- **Status:** Not Executed
- **Preconditions:** User completed initial Signup step and is on `/signup`.
- **Steps:**
  1. Leave required fields (`Password`, `First name`, `Last name`, `Address`, `State`, `City`, `Zipcode`, `Mobile Number`) blank and click `Create Account`.
  2. Fill required fields, then test `Password` with `1` character (lower boundary) and `Mobile Number` with letters (`"abcdef"`).
- **Expected Result:**
  - Empty required fields block submission with clear browser/form validation prompts.
  - Observe and document whether weak password (`1` char) or non-numeric phone input is accepted or rejected by the application.

---

### TC-AUTH-005: Login with Valid Credentials
- **Technique:** State Transition (`Logged Out → Logged In`)
- **Priority:** Critical
- **Status:** Not Executed
- **Preconditions:** Active registered account exists (`<valid_email>`, `<valid_password>`). User is logged out.
- **Steps:**
  1. Navigate to `/login`.
  2. Under `Login to your account`, enter `<valid_email>` and `<valid_password>`.
  3. Click `Login`.
- **Expected Result:**
  - User is redirected to `/` with HTTP 200 (or 302 → 200 in DevTools `Network`).
  - Header displays `Logged in as <Name>`, `Logout`, and `Delete Account`.

---

### TC-AUTH-006: Login with Invalid Credentials (Wrong Password / Unknown Email)
- **Technique:** Equivalence Partitioning (Invalid Credentials)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is on `/login`.
- **Test Data:**
  - Case A: Valid email + wrong password (`WrongPass999`)
  - Case B: Unregistered email (`unknown.user.999@example.com`) + any password
- **Steps:**
  1. Enter Case A credentials and click `Login`.
  2. Repeat with Case B credentials.
- **Expected Result:**
  - Both cases remain on `/login` and display `"Your email or password is incorrect!"` (without revealing whether the email exists — good security hygiene).

---

### TC-AUTH-007: Logout Session Termination
- **Technique:** State Transition (`Logged In → Logged Out`)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is logged in.
- **Steps:**
  1. Click `Logout` in the header navigation.
  2. Click browser `Back` button and refresh the page.
- **Expected Result:**
  - User is redirected to `/login`.
  - Header displays `Signup / Login` instead of `Logged in as ...`.
  - Navigating back/refreshing does not restore the authenticated session.

---

### TC-AUTH-008: Account Deletion & Re-Login Prevention
- **Technique:** State Transition (`Logged In → Deleted → Login Attempt`)
- **Priority:** High
- **Status:** Not Executed
- **Preconditions:** User is logged in with a dedicated disposable test account.
- **Steps:**
  1. Click `Delete Account` in the header.
  2. Verify `"ACCOUNT DELETED!"` message and click `Continue`.
  3. Navigate to `/login` and attempt to log in using the deleted account's email and password.
- **Expected Result:**
  - Account is removed and session is cleared.
  - Subsequent login attempt fails with `"Your email or password is incorrect!"`.
