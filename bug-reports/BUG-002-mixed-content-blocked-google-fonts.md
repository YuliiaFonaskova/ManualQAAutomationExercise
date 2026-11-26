# BUG-002: Mixed Content console errors block Google Fonts stylesheets on HTTPS

- **Module:** Home & Global Navigation (`NAV-01`)
- **Severity:** Low (site functions normally, but intended fonts fail to load and trigger browser security blocks)
- **Priority:** P4 (cosmetic typography fallback + console noise; easy fix by switching `http://` to `https://`)
- **Environment:** Google Chrome 158.0.8127.37 (64-bit), Windows 10 Home 22H2, `https://automationexercise.com/`
- **Status:** Open

## Preconditions
- Open Chrome DevTools (`F12`) on the `Console` tab.

## Steps to Reproduce
1. Navigate to `https://automationexercise.com/`.
2. Refresh the page (`F5`) and inspect the `Console` tab.

## Expected Result
- All stylesheet resources load over HTTPS without `Mixed Content` blocking errors in the browser console.

## Actual Result
- Chrome blocks 3 Google Fonts stylesheets (`Roboto`, `Open Sans`, `Abel`) requested from `(index):19` over insecure `http://`, causing the page to fall back to default system fonts.

## DevTools Evidence
- **Console errors (`(index):19`):**
```text
Mixed Content: The page at 'https://automationexercise.com/' was loaded over HTTPS, but requested an insecure stylesheet 'http://fonts.googleapis.com/css?family=Roboto:400,300,400italic,500,700,100'. This request has been blocked; the content must be served over HTTPS.
Mixed Content: The page at 'https://automationexercise.com/' was loaded over HTTPS, but requested an insecure stylesheet 'http://fonts.googleapis.com/css?family=Open+Sans:400,800,300,600,700'. This request has been blocked; the content must be served over HTTPS.
Mixed Content: The page at 'https://automationexercise.com/' was loaded over HTTPS, but requested an insecure stylesheet 'http://fonts.googleapis.com/css?family=Abel'. This request has been blocked; the content must be served over HTTPS.
```
- **Screenshot:**

![Mixed Content errors in Chrome DevTools Console](./screenshots/BUG-001-002-header-overlap-and-console.jpg)
