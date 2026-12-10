# Test Summary Report: ScootArea

| | |
|---|---|
| **Project** | ScootArea, electric scooter sales platform |
| **Document** | Test Summary Report |
| **Author** | Luka Kharaishvili |
| **Date** | December 2026 |
| **Environment** | Windows 11, laptop, Firefox, test environment |
| **Related documents** | `Test-Plan.md`, `ScootArea-TestCases.xlsx`, `ScootArea-BugReports.xlsx` |

## 1. Summary

Manual and API testing covered Login, Registration, Navigation, Cart and Order/Checkout. Of 78 planned test cases, 72 were executed: 57 passed and 15 failed. 6 test cases are still not run.

The pass rate of executed cases is **79%**. 8 bugs are logged: 4 High, 2 Medium, 2 Low, and no Critical.

**Release recommendation: not ready for release.** Spare parts cannot be purchased, discounted products are charged at the full price, delivery fees are inconsistent, and duplicate accounts can be created with an uppercase email.

## 2. Results by module

| Module | Total | Passed | Failed | Not run | Pass rate (executed) |
|---|---|---|---|---|---|
| Login | 20 | 15 | 2 | 3 | 88% |
| Registration | 18 | 14 | 3 | 1 | 82% |
| Navigation | 14 | 9 | 5 | 0 | 64% |
| Cart | 7 | 6 | 0 | 1 | 100% |
| Order / Checkout | 19 | 13 | 5 | 1 | 72% |
| **Total** | **78** | **57** | **15** | **6** | **79%** |

Navigation and Order/Checkout have the lowest pass rates. Order/Checkout is the most important module for the business, because it handles prices, fees and purchases.

## 3. Bugs

### Logged bugs

| ID | Title | Severity | Priority | Status |
|---|---|---|---|---|
| BUG-ORDER-001 | Created order stores the full price (1599) instead of the discounted price (1449) | High | High | New |
| BUG-ORDER-002 | Delivery fee in the created order differs from the fee shown at checkout | High | High | New |
| BUG-ORDER-003 | Checkout shows the same generic error for empty address, comment and email | Low | Low | New |
| BUG-ORDER-004 | Spare parts cannot be purchased ("Validation failed") | High | High | New |
| BUG-REG-001 | Registration with an existing email in uppercase creates a duplicate account | High | High | New |
| BUG-NAV-001 | Discount percentage on some product cards is wrong (0% instead of 9%) | Medium | High | New |
| BUG-NAV-002 | Sorting by price ignores discounted prices | Medium | Medium | New |
| BUG-NAV-003 | A logged-in user can open the Login and Register pages | Low | Low | New |

### Bugs by severity

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 4 |
| Medium | 2 |
| Low | 2 |
| **Total** | **8** |

### Bugs by module

| Module | Count |
|---|---|
| Order / Checkout | 4 |
| Navigation | 3 |
| Registration | 1 |
| Login | 0 |

### Failed test cases not yet in the bug report

These failures are recorded in the test case sheet with a Bug ID, and still need a bug report entry:

| Bug ID | Description | Severity |
|---|---|---|
| BUG-LOGIN-001 | Error and lockout messages are not translated into Georgian | Low |
| BUG-REG-002 | No required-field error on the repeat-password field | Low |
| BUG-NAV-004 | Active menu item is not highlighted in the mobile menu | Low |
| BUG-NAV-005 | After login, the user is redirected to the account page instead of the requested page | Low |

## 4. Main risks found

1. **Spare parts cannot be bought.** A whole product category is blocked at checkout. API requests for spare parts return the same "Validation failed" error, so the cause is on the backend.
2. **Wrong prices in orders.** A discounted scooter is saved at the full price (1599 instead of 1449). The same product shows 0% discount on its card, and discounted prices are ignored when sorting. These three may share one cause: the discounted price is not read correctly.
3. **Inconsistent delivery fee.** The fee at checkout and the fee in the created order are different. The correct fee rule needs confirmation.
4. **Duplicate accounts.** Emails are handled case-sensitively, so one person can register more than once. This splits order history and can cause problems with login and password reset.

## 5. What worked well

- Login security checks: SQL injection and XSS strings in the email field are rejected, and lockout after 10 failed attempts works.
- Password storage: passwords are stored as hashes.
- Stock limits: purchase is blocked above the available stock and works at the boundary.
- Access control: guests cannot place orders, regular users cannot open admin pages, and users see only their own orders.
- Double submit does not create duplicate orders, and the cart is cleared after a successful order.

## 6. Not run

| Test case | Description |
|---|---|
| TC-LOGIN-018 | Login with email in different case |
| TC-LOGIN-019 | Password is case-sensitive |
| TC-LOGIN-020 | SQL injection string sent directly to the login API |
| TC-REG-018 | Password and repeat password do not match |
| TC-CART-007 | Quantity 0 or negative |
| TC-ORDER-019 | Buy product with stock 0 |

These cases should be executed before final sign-off, especially the API-level SQL injection check (TC-LOGIN-020) and the stock 0 check (TC-ORDER-019).

## 7. Limitations

- Testing was done on one browser (Firefox), one device and one operating system.
- There is no formal requirements document. Some expected results are based on common practice and need confirmation: lockout threshold, email case-insensitivity, redirect for logged-in users, guest checkout restriction and the delivery fee rule.
- Performance, accessibility and payment testing were not included.
- Two test cases still need results recorded: step 5 of TC-REG-003 (login with the lowercase email) and the direct `/checkout` URL part of TC-CART-006.

## 8. Recommendations

1. Fix the High bugs first: spare parts purchase, order prices, delivery fee and duplicate email handling.
2. Confirm the delivery fee rule and the open requirement questions with the product owner.
3. Normalize emails (lowercase) on registration and add a case-insensitive unique check.
4. Check whether one root cause explains the wrong discount percentage, the wrong order price and the sorting bug.
5. Run the regression set after the fixes, then execute the 6 test cases that are not run.
6. Add the four pending bugs to the bug report.

## 9. Conclusion

The core flows (login, cart, registration with valid data) work, and basic security checks pass. The product is not ready for release, because the checkout has High severity defects that affect purchases and prices. After the High bugs are fixed and the regression set passes, a new test cycle is recommended before release.
