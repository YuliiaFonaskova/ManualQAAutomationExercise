# Test Cases: Registration, Login & Account

Module: Signup, Login, Logout, Delete Account  
URL: `https://automationexercise.com/login`  

### AUTH-001: Register a new user (happy path)
Priority: Critical | Status: Not executed  
Precondition: Logged out. Prepare a new unique email (for example `yuliia.test.2611@example.com`, since the site is public and common emails are already taken).  
Test data: Name `Yuliia QA`, Password `StrongPass!123`, Title `Mrs.`, DOB `15 May 1995`, Address `123 Main St`, Country `Canada`, State `Ontario`, City `Toronto`, Zipcode `M5V 2T6`, Mobile `+14165550199`

**Steps:**
1. Open `/login`.
2. In the "New User Signup!" form, enter Name and the new Email, then click `Signup`.
3. On the next page (`/signup`), check that Name and Email are pre-filled (and Email cannot be edited).
4. Pick `Mrs.`, enter Password and Date of Birth.
5. Fill in the required address fields and click `Create Account`.

Expected: The page shows `ACCOUNT CREATED!`. After clicking `Continue`, the header updates to `Logged in as Yuliia QA` and shows `Logout` and `Delete Account`.

### AUTH-002: Try to register with an already existing email
Priority: High | Status: Not executed  
Precondition: An account with this email already exists; user is logged out.

**Steps:**
1. Open `/login`.
2. In "New User Signup!", type any Name and the already registered email.
3. Click `Signup`.

Expected: Registration does not proceed to `/signup`. Error text `Email Address already exist!` is shown on the page.

### AUTH-003: Signup email format checks [EP]
Priority: Medium | Status: Not executed  
Precondition: User is on `/login`.  
Test data: `yuliia.example.com` (no @), `yuliia@` (no domain), empty field / spaces only

**Steps:**
1. Enter a valid Name in "New User Signup!".
2. Try each invalid email one by one and click `Signup`.

Expected: Validation blocks submission in all 3 cases and keeps the user on `/login`.

### AUTH-004: Registration validation: required vs. optional fields, spaces, dates, and field formats [BVA / EP]
Priority: Medium | Status: Not executed  
Precondition: User passed the first signup step and is on `/signup`.

**Steps:**
1. Leave required fields (`Password`, `First name`, `Last name`, `Address`, `State`, `City`, `Zipcode`, `Mobile Number`) empty and click `Create Account`.
2. Fill only the required fields (leave `Title`, `Date of Birth`, checkboxes, `Company`, and `Address 2` empty) and click `Create Account`.
3. On a new signup, test spaces only (`"   "`) in required text fields, a 1-character password (`a`), `31 February` in Date of Birth, and letters in Mobile Number (`abcdef`).

Expected:
- Empty required fields block submission, while leaving optional fields empty still lets the user register.
- Note whether the form accepts spaces-only text, a 1-char password, `31 February`, or letters in Mobile Number (log serious validation gaps as bugs).

### AUTH-005: Login with valid credentials [State Transition]
Priority: Critical | Status: Not executed  
Precondition: Active test account exists; user is logged out.

**Steps:**
1. Go to `/login`.
2. In "Login to your account", enter valid email and password.
3. Click `Login`.

Expected: Redirects to the home page (`302` -> `200` or `200` in DevTools Network). The header shows `Logged in as <Name>`, `Logout`, and `Delete Account`.

### AUTH-006: Login with wrong password or unknown email [EP]
Priority: High | Status: Not executed  
Precondition: User is on `/login`.  
Test data:
- Valid email + wrong password (`WrongPass999`)
- Unregistered email (`unknown.user.999@example.com`) + any password

**Steps:**
1. Try logging in with the valid email and wrong password.
2. Try logging in with the unregistered email.

Expected: In both cases login fails with the same message `Your email or password is incorrect!` (doesn't reveal whether the email exists in the database).

### AUTH-007: Logout ends session properly [State Transition]
Priority: High | Status: Not executed  
Precondition: User is logged in.

**Steps:**
1. Click `Logout` in the header.
2. Press the browser Back button and refresh the page (`F5`).

Expected: Redirects to `/login`, header changes back to `Signup / Login`. Going back and refreshing does not restore the logged-in session.

### AUTH-008: Delete account and check re-login [State Transition]
Priority: High | Status: Not executed  
Precondition: Logged in with a disposable test account (not your main one).

**Steps:**
1. Click `Delete Account` in the header.
2. Check that `ACCOUNT DELETED!` appears and click `Continue`.
3. Go to `/login` and try to log in with the deleted email and password.

Expected: The account is deleted and logging in again fails with `Your email or password is incorrect!`.
