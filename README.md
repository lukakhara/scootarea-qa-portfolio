# ScootArea QA Project

Manual and API testing of **ScootArea**, an electric scooter sales platform (Next.js frontend, REST API, PostgreSQL database).

The project covers test design, test execution, bug reporting, and verification of bugs at the API (Postman) and database (SQL) level.

Every bug is backed by three levels of evidence stored in the repo: a UI screenshot, the Postman request and response, and the SQL query that checks the same value in the database.

## Scope

| Module | Covered |
|---|---|
| Login | Valid and invalid credentials, validation, SQL injection and XSS strings, lockout after failed attempts, session, logout, protected pages |
| Registration | Valid data, duplicate email, email format, password length (BVA), required fields, terms, languages, mobile viewport |
| Navigation | Header links, active menu item, pagination, price sorting, discount display, 404 page, route protection, language switch |
| Cart | Add, remove, merge quantities, totals, persistence, empty cart |
| Order / Checkout | Delivery and pickup fees, stock boundaries, required fields, guest restriction, double submit, order history isolation |

Languages tested: English and Georgian (ka/en).

**Not covered:** performance, load, accessibility audit, payment gateways, cross-browser testing beyond Firefox.

## Test environment

- OS: Windows 11, laptop
- Browser: Firefox
- Tools: Postman, PostgreSQL client, Excel
- Application: ScootArea, test environment

## Results

| Metric | Value |
|---|---|
| Test cases | 78 |
| Executed | 72 |
| Passed | 57 |
| Failed | 15 |
| Not run | 6 |
| Pass rate (executed) | 79% |
| Bugs logged | 8 |

Bugs by severity: **Critical 0 · High 4 · Medium 2 · Low 2**

Test design techniques used: equivalence partitioning (EP), boundary value analysis (BVA), decision table, state transition, error guessing, plus checklist, security and data-consistency checks.

## Key bugs

| ID | Bug | Severity |
|---|---|---|
| BUG-ORDER-004 | Spare parts cannot be purchased (API and UI return "Validation failed") | High |
| BUG-REG-001 | Registering with an existing email in uppercase creates a duplicate account | High |
| BUG-ORDER-001 | Created order stores the full price (1599) instead of the discounted price (1449) | High |
| BUG-ORDER-002 | Delivery fee in the created order differs from the fee shown at checkout | High |
| BUG-NAV-001 | Discount percentage on some product cards is wrong (0% instead of 9%) | Medium |
| BUG-NAV-002 | Sorting by price ignores discounted prices | Medium |

Each bug has steps to reproduce, expected and actual results, a linked test case, the SQL query and Postman request used to verify it, and screenshots.

## Repository structure

```
scootarea-qa/
├── README.md
├── test-plan/
│   └── Test-Plan.md
├── test-cases/
│   └── ScootArea-TestCases.xlsx
├── bug-reports/
│   ├── ScootArea-BugReports.xlsx
│   └── evidence/
│       ├── BUG-ORDER-001/
│       ├── BUG-ORDER-004/
│       └── BUG-REG-001/
├── api-testing/
│   ├── ScootArea.postman_collection.json
│   └── ScootArea.postman_environment.json
├── sql/
│   └── bug-queries.sql
└── reports/
    └── Test-Summary-Report.md
```

| Folder | Content |
|---|---|
| `test-plan` | Scope, approach, environment, entry and exit criteria, risks |
| `test-cases` | Test cases with preconditions, test data, steps, expected and actual results, status, severity, priority, technique, regression flag and linked bug ID. Includes a summary sheet and a change log |
| `bug-reports` | Bug reports with severity, priority, environment, linked test case, SQL query, Postman request and evidence links |
| `api-testing` | Postman collection and environment (no real tokens or credentials) |
| `sql` | `SELECT` queries used to verify bugs in the database, with the bug ID in a comment above each query |
| `reports` | Test summary: pass rate, bugs by severity, risks, release recommendation |
| `jira` | bugs were logged and tracked in Jira (free plan, project `SCOOT`) through the full lifecycle: To Do → In Progress → Ready for Retest → Done (or Reopened).
## How a bug is verified

For each bug the same value is compared at three points:

1. **Database:** what is stored (SQL query)
2. **API:** what the backend returns (Postman request)
3. **UI:** what the user sees

## Bug tracking in Jira

Bugs were logged and tracked in Jira (free plan, project `SCOOT`) through the full lifecycle: To Do → In Progress → Ready for Retest → Done.

![Jira board](Jira/board.png)
![Bug ticket](Jira/bug-ticket-SCRUM-7.png)
![Bug ticket](Jira/bug-ticket-SCRUM-7(2).png)
![Dashboard and filters](Jira/dashboard.png)

Issue export: [`Jira/scootarea-issues.csv`](Jira/scootarea-issues.csv)

The difference between the three points shows which layer (frontend, backend or database) is the likely source of the bug.

Example, BUG-REG-001 (duplicate email):

```sql
-- BUG-REG-001: two accounts exist for the same email in different case
SELECT id, email, "createdAt"
FROM "User"
WHERE LOWER(email) = LOWER('johndoe@mail.com');
```

## Files

- Test cases: [`test-cases/ScootArea-TestCases.xlsx`](test-cases/ScootArea_Manual_Test_Cases.xlsx)
- Bug reports: [`bug-reports/ScootArea-BugReports.xlsx`](bug-reports/Scoot_Area_bug_reports.xlsx)
- Postman collection: [`api-testing/ScootArea.postman_collection.json`](api-testing/Authentication.postman_collection.json)
- SQL queries: [`sql/bug-queries.sql`](sql/bug-queries.sql)
- Test summary: [`reports/Test-Summary-Report.md`](reports/Test-Summary-Report.md)

## Notes

- 6 test cases are still marked "Not run" (uppercase email login, password case sensitivity, SQL injection through the API, password mismatch, quantity 0 or negative, stock 0).
- Test data is fictional. No real passwords, tokens or personal data are stored in this repository.

## Author

Luka Kharaishvili, QA and frontend developer, Tbilisi, Georgia
