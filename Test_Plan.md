# Test Plan: Automation Exercise (E-Commerce Demo Website)

| | |
|---|---|
| **Project** | Functional and exploratory testing of a public e-commerce demo website |
| **Application under test** | https://automationexercise.com |
| **Prepared by** | Alina Idrees |
| **Version** | 1.0 |
| **Test period** | 21 Dec 2026 to 30 Dec 2026 |

## 1. Introduction and objective

Automation Exercise is a public demo e-commerce website built for testers to practice on. This plan describes how I will test its main customer-facing features: registration, login, product browsing and search, cart, checkout, the contact form, and newsletter subscription.

The objectives are to:
- verify that each feature behaves as a customer would reasonably expect
- find and report defects with clear, reproducible evidence
- practice a complete testing workflow: planning, requirements, test design, execution, defect tracking, and reporting

> **Note:** This is a public practice website, not a client system. The site does not publish formal requirements, so the requirements used here were derived from observing the site and from standard e-commerce behavior. Each requirement is labeled with its basis in the requirements sheet.

## 2. Scope

### In scope
| Module | Main features |
|---|---|
| Signup | New user registration, duplicate email handling, account information form, account deletion |
| Login and Logout | Login with valid and invalid credentials, logout, session behavior |
| Products and Search | Product list, product details, search, category and brand filters, product review |
| Cart | Add to cart, quantity, price and total calculation, remove items |
| Checkout | Login or registration step, address and order review, payment form, order confirmation |
| Contact Us | Contact form fields, file upload, confirmation message |
| Subscription | Newsletter subscription on the home page and cart page |
| UI and Navigation | Header links, page layout, responsive display, consistency of prices |

### Out of scope
- Performance and load testing
- Security and penetration testing (this is not my site, and such scans need the owner's permission)
- Accessibility auditing beyond basic observations
- Testing the underlying server, database, or infrastructure
- Payment processing with real card details (only made-up data is used)

## 3. Test approach

| Test type | Description |
|---|---|
| Functional testing | Each requirement is checked with positive and negative test cases |
| Boundary value analysis and equivalence partitioning | Applied to input fields such as name, email, quantity, and zipcode |
| Negative testing | Empty, invalid, very long, and unusual input |
| Exploratory testing | Two timed sessions of about 45 minutes with a stated goal, with notes on what was tried and found |
| Compatibility testing | Key test cases repeated on a second browser and a phone-sized window |
| UI and usability checks | Layout, broken images, consistency of text and prices |
| API testing (separate Postman work) | The site publishes an API list, which can be tested in the same way as my Restful-Booker project |

Test design follows these steps: derive numbered requirements, write test cases that reference them, write the expected result before running each test, then record the actual result.

## 4. Test environment

| Item | Detail |
|---|---|
| Primary browser | Google Chrome |
| Secondary browser | Mozilla Firefox or Microsoft Edge |
| Operating system | Windows 11 |
| Screen sizes | Desktop, and a phone-sized window (about 390 px wide) |
| Network | Standard home internet connection |
| Tools | Google Sheets or Excel (test cases), Jira (defects), browser DevTools, screenshot tools, Postman (API) |

## 5. Test data

- Only **made-up data** is used. No real names, addresses, passwords, or card numbers.
- Each registration uses a **unique email address** (for example `testuser001@example.com`, `testuser002@example.com`), and the addresses used are recorded in the test case sheet.
- The site is public and shared, so anything entered may be visible to others, and data can be reset at any time.
- Test accounts are deleted at the end of a session where possible.

## 6. Deliverables

| Deliverable | Format |
|---|---|
| Test plan | This document |
| Requirements list with traceability | `AutomationExercise_Test_Cases.xlsx`, Requirements sheet |
| Test cases and execution results | `AutomationExercise_Test_Cases.xlsx`, one sheet per module |
| Defect reports | Jira project, with evidence attached |
| Exploratory testing notes | Markdown file in the repository |
| Test summary report | Markdown file in the repository |
| README | Overview of the project and how to read the files |

## 7. Entry and exit criteria

**Entry criteria**
- The website loads and the main pages are reachable
- The test plan, requirements, and test environment are ready
- Jira and the test case workbook are set up

**Exit criteria**
- All planned test cases have been executed
- All failed test cases have a linked defect in Jira
- Every defect has steps, expected and actual results, severity, priority, and evidence
- The test summary report is complete

## 8. Defect management

Defects are logged in Jira as the **Bug** work type, linked to an epic for the module, using a fixed description template (environment, steps, test data, expected result, actual result, severity, evidence). The related test case ID is added to the bug, and the Jira ID is added to the test case sheet.

**Severity** (impact on the user):

| Level | Meaning | Example |
|---|---|---|
| Critical | A main function is unusable or data is lost | Checkout cannot be completed |
| High | A major function fails or gives wrong results | Cart total is calculated incorrectly |
| Medium | A function fails but has a workaround, or validation is missing | An invalid email address is accepted |
| Low | Cosmetic or minor issue | Spelling mistake or minor misalignment |

**Priority** (urgency of the fix): High, Medium, or Low, set separately from severity.

**Workflow statuses:** Open, In Progress, Ready for Retest, Closed. Because this is a public demo site, fixes are not expected, so most defects will stay Open and are marked as such in the final report.

## 9. Schedule

| Days | Activity |
|---|---|
| 1-2 | Explore the site, write the test plan and requirements |
| 3-7 | Write and execute test cases module by module, log defects |
| 8-9 | Exploratory sessions, cross-browser and responsive checks |
| 10-11 | API tests in Postman |
| 12-14 | Test summary report, README, and upload to GitHub |

## 10. Risks and assumptions

| Risk or assumption | Impact and handling |
|---|---|
| The site is shared and may be slow, down, or reset | Retry later, and record the date and time of each test run |
| No official requirements exist | Requirements are derived from observation and standard practice, each labeled with its basis |
| Other users' activity may affect shared data | Use unique data, and repeat suspicious failures before logging them |
| Behavior may change over time | Record the date of every test run |
| Some behavior is ambiguous | Record the observed behavior, state the assumption, and log it as an observation rather than a defect when the correct behavior is unclear |

## 11. Roles

One tester (Alina Idrees) is responsible for planning, test design, execution, defect reporting, and the summary report.

## 12. Traceability

Every test case references one or more requirement IDs. The Requirements sheet lists each requirement with its module, basis, and priority. At the end, I will check that every requirement has at least one executed test case.
