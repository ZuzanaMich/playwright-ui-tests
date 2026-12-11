# Playwright UI Tests

Automated end-to-end (E2E) UI tests written in **Playwright** (TypeScript).

## What the Tests Cover

- **`tests/kaktusy.spec.ts`** – verifies page load and title, main heading, and navigation across sections and plant entries on [cactus-collection.pages.dev](https://cactus-collection.pages.dev/).
- **`tests/login.spec.ts`** – tests the [saucedemo.com](https://www.saucedemo.com/) demo e-shop, organized with `test.describe` groups and `test.beforeEach` hooks:
  - **Login:** positive login and negative login with invalid password error validation.
  - **End-to-end checkout:** adding a product to the cart, completing the checkout form, and verifying order confirmation.
  - **Product sorting:** sorting products by price (low to high).
  - **Cart management:** removing an item from the cart and verifying it is no longer visible (negative assertion).

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS)

## Running the Tests Locally

1. Install dependencies and Playwright browsers:
   ```bash
   npm ci
   npx playwright install
   ```

2. Run all tests:
   ```bash
   npx playwright test
   ```

3. Open the HTML test report:
   ```bash
   npx playwright show-report
   ```

## Continuous Integration (GitHub Actions)

Tests are configured to run automatically via GitHub Actions (`.github/workflows/playwright.yml`) on every `push` and `pull_request` to the `main` or `master` branch, and can also be triggered manually (`workflow_dispatch`). After each run, the HTML Playwright report is uploaded as a build artifact.
