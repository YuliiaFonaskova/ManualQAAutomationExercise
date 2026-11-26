# BUG-010: Contact Us form allows uploading and submitting executable (.exe) files

- **Module:** Contact Us (`FORM-003`)
- **Severity:** High (missing file-type validation allows uploading potentially dangerous executable files)
- **Priority:** P2 (security and file-upload validation risk on a public form)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/contact_us`
- **Status:** Open

## Preconditions
- User is on `https://automationexercise.com/contact_us`.

## Steps to Reproduce
1. Fill in `Email` (and optionally `Name`, `Subject`, `Message`).
2. Click `Choose File` and select an `.exe` file.
3. Click `Submit` and confirm `OK` on the browser confirmation popup.

## Expected Result
- The form should restrict allowed attachment types (for example images, `.pdf`, `.txt`, `.docx`) and reject executable files (`.exe`) with a clear validation error.

## Actual Result
- Selecting and submitting an `.exe` file is accepted with no warning or restriction, and the form displays `"Success! Your details have been submitted successfully."`.
