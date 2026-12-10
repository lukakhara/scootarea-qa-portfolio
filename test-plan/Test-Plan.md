# Test Plan: ScootArea

| | |
|---|---|
| **Project** | ScootArea, electric scooter sales platform |
| **Document** | Test Plan |
| **Author** | Luka Kharaishvili |
| **Version** | 1.0 |
| **Date** | December 2026 |

## 1. Introduction

ScootArea is a web platform for selling electric scooters, accessories and spare parts. It has a Next.js frontend, a REST API and a PostgreSQL database, and supports English and Georgian (ka/en).

This plan describes what is tested, how, in which environment, and when testing is complete.

## 2. Objectives

- Verify that the main user flows work: login, registration, navigation, cart and checkout.
- Find functional, validation, data consistency and basic security defects before release.
- Verify suspected defects at the API (Postman) and database (SQL) level, so each bug report points to the likely failing layer.
- Provide a clear test summary and a release recommendation.

## 3. Scope

### In scope

| Module | Areas |
|---|---|
| Login | Valid and invalid credentials, field validation, SQL injection and XSS strings, lockout after failed attempts, session, logout, protected pages, translations |
| Registration | Valid data, duplicate email, email format, password length, required fields, terms, translations, mobile layout |
| Navigation | Header links, active menu item, pagination, price sorting, discount display, 404 page, route protection, language switch |
| Cart | Add, remove, quantity changes, totals, persistence, empty cart |
| Order / Checkout | Delivery and pickup fees, stock limits, required fields, guest restriction, double submit, order history, cart cleared after order |

### Out of scope

- Performance and load testing
- Accessibility audit
- Payment gateway testing
- Cross-browser testing beyond Firefox
- Admin panel functionality (only access control from a regular user is checked)
- Automated UI tests

## 4. Test approach

### Test types

- **Functional testing:** the main user flows and business rules
- **Negative and validation testing:** invalid, empty and boundary input
- **Security checks (basic):** SQL injection and XSS strings, password storage, access control, order isolation between users
- **Data consistency testing:** the same value compared across the UI, API and database
- **Localization testing:** English and Georgian messages and labels
- **UI checks:** layout on mobile viewport, active menu state
- **API testing:** requests sent with Postman to confirm backend behavior
- **Regression testing:** a regression set is marked in the test case sheet and is re-run after each fix

### Test design techniques

Equivalence partitioning, boundary value analysis, decision table, state transition, error guessing, and checklist-based testing.

### Bug verification

For each bug, the same value is compared at three points:

1. Database (SQL query)
2. API response (Postman)
3. User interface

The result shows whether the likely source is the frontend, the backend or the database. The finding is recorded as a "suspected layer" in the bug report.

## 5. Test environment

| Item | Value |
|---|---|
| Operating system | Windows 11 |
| Device | Laptop |
| Browser | Firefox (current version) |
| Application | ScootArea, test environment |
| API testing | Postman |
| Database | PostgreSQL (read access, `SELECT` queries only) |
| Documentation | Excel, Markdown, GitHub |
| Bug tracking | Excel bug report sheet (and Jira, if used) |

## 6. Test data

- Test accounts: registered users, a second user for order isolation tests, and a regular (non-admin) user.
- Products: scooters (with and without discount), accessories, and spare parts.
- Stock values: a product with limited stock (10 units) and a product with stock 0.
- Cart subtotals for delivery fee boundaries: 1499, 1500 and 1501 GEL.
- All data is fictional. No real personal data, passwords or tokens are stored in the repository.

## 7. Entry and exit criteria

### Entry criteria

- The application is deployed and reachable in the test environment.
- Test accounts and test products exist.
- Test cases are written and reviewed.
- Postman collection and database read access are available.

### Exit criteria

- All planned test cases are executed (status Pass or Fail, none left as Not run without a reason).
- No open Critical or High bugs without a documented decision.
- All failed test cases are linked to a bug.
- The regression set is re-run after fixes.
- The test summary report is completed.

## 8. Defect management

### Severity (impact on the system)

| Level | Meaning |
|---|---|
| Critical | System unusable, data loss, security breach |
| High | A main function is broken or customers are affected financially |
| Medium | A function works incorrectly, with a workaround |
| Low | Cosmetic or minor issue |

### Priority (urgency of the fix)

| Level | Meaning |
|---|---|
| High | Fix before release |
| Medium | Fix in the next planned cycle |
| Low | Fix when time allows |

### Bug status flow

New → Open → In progress → Fixed → Verified → Closed (or Reopened)

### Bug report fields

ID, title, environment, preconditions, steps to reproduce, expected result, actual result, severity, priority, attachments, status, linked test case, SQL query, Postman request, and an evidence link.

## 9. Deliverables

| Deliverable | File |
|---|---|
| Test plan | `test-plan/Test-Plan.md` |
| Test cases | `test-cases/ScootArea-TestCases.xlsx` |
| Bug reports and evidence | `bug-reports/` |
| Postman collection | `api-testing/` |
| SQL queries | `sql/bug-queries.sql` |
| Test summary report | `reports/Test-Summary-Report.md` |

## 10. Risks and assumptions

| # | Risk or assumption | Impact | Mitigation |
|---|---|---|---|
| 1 | There is no formal requirements document. Some expected results are based on common practice, not confirmed rules. | A test may report a defect that is a design decision | Confirm with the product owner: lockout after 10 failed attempts, email case-insensitivity, redirect of logged-in users from /login and /register, guest checkout restriction, delivery fee rule |
| 2 | The delivery fee rule is unclear (10 GEL or 50 GEL for orders under 1500 GEL) | Wrong expected result for the fee tests | Confirm the pricing rule before final classification |
| 3 | Only one browser and one device are used | Browser-specific defects are not found | Documented as a limitation |
| 4 | Test environment data can change (stock, orders) | Results of stock tests depend on execution order | Reset the stock to 10 before the stock tests |
| 5 | Some checks need direct API and database access | Bugs cannot be traced to a layer without it | Postman and read-only SQL access are part of the entry criteria |
| 6 | Several cases are marked Not run | Coverage gap | Execute before final sign-off (see the summary report) |

## 11. Roles

| Role | Person | Responsibility |
|---|---|---|
| QA engineer | Luka Kharaishvili | Test design, execution, bug reporting, API and SQL verification, reporting |
