GovTech Technical Assessment: E2E Playwright Automation
This repository contains the end-to-end (E2E) automation suite for the GraphCommerce storefront, developed as part of a technical assessment. The project automates a multi-item purchase flow, specifically verifying product details, size selection, and a non-pickup shipping configuration to Singapore.

Project Overview
The automation is built using Playwright with the Page Object Model (POM) design pattern. It includes a shared BasePage to handle complex browser behaviors such as lazy-loading and dynamic scrolling.

Key Requirements Met:

AC1: Automated selection of multiple items from the "Hot & New" section, including price and size verification.

AC2: Completion of the shipping form for a Singapore address with a non-pickup shipping method, followed by a final review of the grand total.

Prerequisites
Node.js: Version 16 or higher.

Hardware: Developed and tested on MacBook Pro.

Browser Engines: Compatible with Chromium and Webkit (Safari).

Setup Instructions
Install Dependencies:

Bash

npm install
Install Playwright Browsers:

Bash

npx playwright install
Running Tests
You can run the tests across all configured browsers or target specific environments. Due to the dynamic nature of the storefront, tests are optimized for a single-worker execution to ensure state stability.

Run all tests (Headless):

Bash

npx playwright test
Run specific test file (Headed mode):

Bash

npx playwright test tests/checkout.spec.ts --headed --workers=1 --retries=0
Debug Mode:

Bash

npx playwright test --debug
Project Structure
src/pages/: Contains Page Objects (BasePage, ProductPage, CartPage, CheckoutPage).

src/locators/: Centralized storage for stable CSS and XPath selectors.

src/testData/: Data files containing shipping addresses for Singapore and product names.

src/tests/: E2E test specifications.

Technical Highlights
BasePage Inheritance: Centralized scrollToElement logic to handle lazy-loaded elements via mouse.wheel increments.

Resilient Locators: Avoidance of dynamic IDs in favor of stable attributes like name and role.

Webkit Stability: Implemented hybrid interaction logic (Click and Enter) to ensure form submission during heavy page hydration.

Dynamic Size Handling: Logic to detect out-of-stock (disabled) sizes and automatically select an available alternative.