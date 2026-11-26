# BUG-011: Contact Us form submits an empty inquiry when only Email is filled

- **Module:** Contact Us (`FORM-003`)
- **Severity:** Medium (users can submit completely empty support messages with no subject or text)
- **Priority:** P3 (missing required-field validation creates useless support tickets)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/contact_us`
- **Status:** Open

## Preconditions
- User is on `https://automationexercise.com/contact_us`.

## Steps to Reproduce
1. Enter a valid email address in `Email` (for example `yuliia.contact@example.com`).
2. Leave `Name`, `Subject`, `Message`, and file attachment empty.
3. Click `Submit` and press `OK` on the browser confirmation popup.

## Expected Result
- At minimum `Message` (and ideally `Name` / `Subject`) should be required before submitting a support request.

## Actual Result
- The form submits with only `Email` filled and shows `"Success! Your details have been submitted successfully."`.
