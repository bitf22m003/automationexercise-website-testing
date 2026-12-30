# Automation Exercise: Website Testing (Test Plan, Test Cases and Bug Reports)

Manual functional testing of a public e-commerce demo website: a test plan, 45 requirements, 173 test cases across 8 modules, and 17 defects tracked in Jira.

> **Note:** The site under test, [Automation Exercise](https://automationexercise.com), is a public demo website built for practicing testing. It is not a client system, and it publishes no formal requirements. The requirements in this project were written by me from observing the site and from standard e-commerce behavior, and each one is labeled with its basis.

## Summary

| Item | Result |
|---|---|
| Modules tested | 8 |
| Requirements | 45 |
| Test cases | 173 |
| Passed | 143 (about 83%) |
| Failed | 30 |
| Defects logged in Jira | 17 (KAN-16 to KAN-32) |
| Testing period | December 2026 |

The 30 failed test cases trace back to **17 distinct defects**. Failures that share one root cause are logged as a single defect.

## What is in this repository

| File | Description |
|---|---|
| `AutomationExercise_Test_Cases.xlsx` | Requirements sheet plus one test case sheet per module, with results and Bug IDs |
| `Test_Plan.md` | Scope, approach, environment, entry and exit criteria, defect handling, risks |
| `api-tests/` | Postman collection and scripts for the site's 14 documented APIs (see the API testing section) |
| `README.md` | This file |

## Scope

**Tested:** registration, login and logout, product list and details, search, category and brand filters, product reviews, cart, checkout and payment form, contact form, newsletter subscription, header navigation, responsive layout (phone width), and a second browser.

**Out of scope:** performance and load testing, security and penetration testing (this is not my site), accessibility auditing, and real payment or personal data. Only made-up data was used.

## Requirements

The Requirements sheet lists 45 numbered requirements, each with its module, priority, and **basis**:

| Basis | Count |
|---|---|
| Site's published scenarios (the flows the site itself describes) | 17 |
| Observed on the site | 6 |
| Published scenario plus assumption | 3 |
| Assumed standard practice (for example password length, field limits, payment validation) | 19 |

Every test case references at least one requirement, and every requirement is covered by at least one test case.

| Module | Requirements |
|---|---|
| Signup | 9 |
| Login | 4 |
| Products and Search | 8 |
| Cart | 7 |
| Checkout | 6 |
| Contact Us | 3 |
| Subscription | 3 |
| UI and Navigation | 5 |

## Test cases

Each module has its own sheet. The columns are:

| Column | Purpose |
|---|---|
| Test ID | Unique ID, for example SIGNUP-001 or CART-014 |
| Test Scenario | The broader behavior being checked |
| Test Description | What this individual test verifies |
| Preconditions | State required before the test |
| Steps | Numbered steps to reproduce |
| Test Data | The exact values used |
| Expected | Result decided from the requirement **before** running the test |
| Actual | What the site really did |
| Status | Pass or Fail |
| Priority | High, Medium or Low |
| Requirement ID | The requirement(s) the test checks |
| Bug ID | The Jira ticket for a failed test |

### Results by module

| Module | Test cases | Passed | Failed |
|---|---|---|---|
| Signup | 22 | 15 | 7 |
| Login | 17 | 17 | 0 |
| Products and Search | 32 | 30 | 2 |
| Cart | 27 | 26 | 1 |
| Checkout | 31 | 21 | 10 |
| Contact Us | 15 | 10 | 5 |
| Subscription | 14 | 11 | 3 |
| UI and Navigation | 15 | 13 | 2 |
| **Total** | **173** | **143** | **30** |

## Defects found

Defects were logged in Jira (project "Automation Exercise Testing") as the **Bug** work type, linked to an epic per module, using a fixed description template: environment, steps, test data, expected result, actual result, severity, and evidence. The full text of each ticket is in `Bug_Tickets.md`.

| Jira ID | Defect | Module | Severity / Priority | Test cases |
|---|---|---|---|---|
| KAN-16 | Name, first name and last name fields accept more than 100 characters | Signup | Low / Low | SIGNUP-011, 016, 017 |
| KAN-17 | Account can be created with a password shorter than 8 characters | Signup | Medium / Medium | SIGNUP-013 |
| KAN-18 | Mobile number accepts letters and more than 15 digits | Signup | Low / Medium | SIGNUP-018, 019 |
| KAN-19 | Zipcode accepts letters and symbols | Signup | Low / Low | SIGNUP-020 |
| KAN-20 | Product can be added with quantity 0 or a negative quantity | Products and Search, Cart | High / High | PRODUCT-008, 009, CART-014 |
| KAN-21 | Order is confirmed with an invalid card number | Checkout | High / High | CHECKOUT-017, 018, 019 |
| KAN-22 | Order is confirmed with an invalid CVC | Checkout | Medium / Medium | CHECKOUT-020 |
| KAN-23 | Order is confirmed with an expired date, an invalid month or an invalid year | Checkout | Medium / Medium | CHECKOUT-021, 022, 023 |
| KAN-24 | Downloaded invoice contains only a name and a total | Checkout | Low / Low | CHECKOUT-025 |
| KAN-25 | Order can be placed from the checkout page with an empty cart and without logging in | Checkout | High / High | CHECKOUT-029, 030 |
| KAN-26 | Contact form is submitted with an empty name, subject or message | Contact Us | Medium / Medium | CONTACT-005, 006, 008, 009 |
| KAN-27 | Contact form accepts a message of more than 5000 characters | Contact Us | Low / Low | CONTACT-012 |
| KAN-28 | Subscription accepts a very long email address | Subscription | Low / Low | SUBSCRIBE-011 |
| KAN-29 | No message when the same email address subscribes twice | Subscription | Low / Low | SUBSCRIBE-012 |
| KAN-30 | Subscription box and button touch each other at phone width | Subscription | Low / Low | SUBSCRIBE-014 |
| KAN-31 | Product image and description overlap on the review order page at phone width | UI and Navigation | Medium / Medium | UI-011 |
| KAN-32 | A page that does not exist opens the home page instead of a not-found message | UI and Navigation | Low / Low | UI-015 |

**By severity:** 3 High, 5 Medium, 9 Low.

### What the results show
- **Missing input validation is the main weakness.** 11 of the 17 defects are fields that accept values they should reject: quantity, card number, CVC, expiry date, password, name, mobile number, zipcode, contact form fields, and email length.
- **The most serious defects** are KAN-20 (a negative quantity can be added to the cart), KAN-21 (an order is confirmed with an invalid card number), and KAN-25 (an order can be placed with an empty cart and without logging in).
- **Login was the strongest area.** All 17 login test cases passed.
- **Several defects depend on assumed requirements.** 19 of the 45 requirements are based on standard practice, not on anything the site states, so defects such as the password length and field limits are recorded as missing validation against those assumptions. Severity ratings reflect the impact if this were a real online shop.

## API testing

The site publishes a list of 14 APIs. I wrote a Postman collection with test scripts for all of them, plus 8 extra checks, in `api-tests/` (`Automation_Exercise_API.postman_collection.json`).

**Limitation:** I could not run these tests successfully against the live API. Requests from Postman received either a JavaScript challenge page or a 403 response saying access was denied by the server's bot protection (the message names Imunify360) and that automation IPs must be whitelisted. Whitelisting can only be done by the site owner, so the API results are not part of the pass and fail figures above. The collection and scripts are provided as written work, and the behavior of the APIs was not verified. My separate [Restful-Booker API Testing](https://github.com/bitf22m003/restful-booker-api-testing) project shows the same Postman techniques running against an API that allows automated testing.

## Test approach and techniques

- **Requirement-based testing:** every test case is traced to a numbered requirement, and each expected result was written before the test was run
- **Boundary value analysis and equivalence partitioning:** quantities, field lengths, password length, expiry dates, and subtotals
- **Negative testing:** empty fields, invalid formats, very long values, special characters, and unusual input
- **Workflow testing:** register, log in, add to cart, check out, pay, download the invoice, and log out
- **Compatibility checks:** phone-sized screen width and a second browser
- **Defect management:** reproducible steps, evidence, severity and priority, and grouping failures by root cause

## Tools

Google Sheets or Excel (requirements and test cases), Jira (defect tracking with an epic per module), Postman (API collection), browser DevTools (responsive and network checks), and screenshot and screen-recording tools.

## Assumptions and limitations

- The site is public and shared, so its data and behavior can change, and results reflect the testing period above.
- Requirements are my own, derived from the site and from standard practice, and are labeled by basis.
- Only made-up data was used for accounts, addresses, and payment details.
- API tests were written but not executed against the live API (see above).
- Where the correct behavior was unclear, the test case expected result says to record what happens, and the outcome was judged afterward.

## How to read this project

1. Start with `Test_Plan.md` for the scope and approach.
2. Open the **Requirements** sheet, then any module sheet, and follow a requirement to its test cases.
3. For a failed test case, use its Bug ID written against that failed test case.


Feedback and suggestions are welcome.
