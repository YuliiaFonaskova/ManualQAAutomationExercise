# BUG-001: Top anchor ad banner overlaps the site logo in the header

- **Module:** Home & Global Navigation (`NAV-02`)
- **Severity:** Medium (the logo is partially covered, making it harder to see and click to return home)
- **Priority:** P3 (hurts first impression and navigation usability, though menu links below still work)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/`
- **Status:** Open

## Preconditions
- Open `https://automationexercise.com/` in Chrome without an ad blocker.

## Steps to Reproduce
1. Load the home page `https://automationexercise.com/`.
2. Wait 1-2 seconds for the top ad banner to appear above the header.
3. Look at the `Automation Exercise` logo in the top-left corner.

## Expected Result
- Any top ad slot should push the page content down instead of floating on top of the header logo. The `Automation Exercise` logo must remain 100% visible and clickable.

## Actual Result
- The top ad banner overlaps more than half of the `Automation Exercise` logo in the header, hiding the upper part of the logo and blocking clicks on the covered area.

## Evidence
- **Screenshot:**

![Top ad banner overlapping the Automation Exercise logo](./screenshots/BUG-001-002-header-overlap-and-console.jpg)
