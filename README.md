# Manual QA Portfolio: Automation Exercise

This repository contains my manual QA documentation and test runs for [Automation Exercise](https://automationexercise.com/) (web store + its REST API on [/api_list](https://automationexercise.com/api_list)).

I already have a few automation projects on Toolshop, so here I wanted to focus strictly on manual QA without test code: how I break down requirements, spot business risks, design test cases, check issues in Chrome DevTools, and test API requests in Postman.

Since I have 6+ years of experience in e-commerce (as a content manager and head of an e-commerce department), I paid special attention to real online store pain points: keeping cart items after a guest registers at checkout, quantity and price math, catalog filters vs. displayed counts, form validation, and invoice downloads.

## Current progress

- Product & risk analysis: done
- Test plan: done
- Functional & responsive checklist: ready to run
- Test cases (4 modules): ready to run
- Exploratory testing & bug reports: in progress
- Postman API testing (`/api_list`): planned next

## What I'm testing and how

- **UI & cross-browser:** Chrome (main full run + DevTools Network/Console + mobile viewports `1920x1080`, `1366x768`, `390x844`), plus core purchase flow checks in Firefox and Edge.
- **Test design techniques:**
  - Equivalence Partitioning for email validation, search inputs, registration fields, and payment forms
  - Boundary Value Analysis for product quantity (`-1`, `0`, `1`, `4`), password length, and empty search queries
  - Decision Table for checkout rules (guest vs. logged-in user, empty vs. non-empty cart, valid vs. invalid payment)
  - State Transition for account lifecycle (signup, logout, delete, re-login) and cart persistence
- **API testing:** Postman Desktop (checking status codes, JSON `responseCode` vs. actual HTTP status, payloads, and negative cases from `/api_list`).

## Repository contents

- `docs/01-product-and-risk-analysis.md` - store modules, testing scope, and risk matrix
- `docs/02-test-plan.md` - test strategy, browsers, screen sizes, entry/exit criteria, severity/priority rules
- `checklists/functional-and-ui-checklist.md` - functional, cross-browser, and responsive checklist
- `test-cases/01-auth-and-account.md` - signup, login, logout, account deletion
- `test-cases/02-catalog-and-search.md` - catalog, category/brand filters, search, product page, reviews
- `test-cases/03-cart-and-checkout.md` - cart math, checkout rules, payment, invoice download
- `test-cases/04-contact-and-forms.md` - Contact Us form with file upload and footer newsletter

Bug reports (`bug-reports/`), exported Postman files (`api-testing/`), and the final summary report will be added once I finish running the tests.
