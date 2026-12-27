# SauceDemo QA Testing

Manual testing of the [SauceDemo](https://www.saucedemo.com) e-commerce web app:
test planning, test case design and execution, and defect reporting.

## Summary

| Item | Result |
|------|--------|
| Test cases designed and executed | 59 |
| Passed / Failed | 56 / 3 |
| Bugs reported | 2 confirmed + 1 suggestion |
| Environment | Google Chrome 159.0.8154.113, Windows |
| Defect tracking | Jira (free plan): 3 work items, see screenshots/jira-board.png |

## Scope

- Login (valid, invalid, empty fields, locked-out user, direct URL access)
- Products (display, add/remove, sorting, product details)
- Cart (add/remove, Continue Shopping, empty cart)
- Checkout (form validation, price calculation, order completion, receipt PDF)
- Side menu (All Items, About, Logout, Reset App State, Dynamic Catalog)

## Techniques Used

- **Equivalence Partitioning:** valid / empty / invalid inputs on login and checkout forms
- **Negative Testing:** wrong credentials, empty required fields, empty cart checkout
- **Exploratory Testing:** direct URL access, Back button after logout, receipt PDF content

## Bugs Found

| ID | Title | Severity |
|----|-------|----------|
| [BUG-01](bug_reports/BUG-01-checkout-with-empty-cart.md) | Checkout can be completed with an empty cart | Medium |
| [BUG-02](bug_reports/BUG-02-blank-first-name-receipt.md) | Space-only First Name accepted; receipt has no first name | Low |
| [BUG-03](bug_reports/BUG-03-numeric-first-name-accepted.md) | Numeric-only First Name accepted (suggestion) | Low |

## Jira

The same defects were logged in Jira using a team-managed Bug tracking board
(SQSDQA-1 to SQSDQA-3), with priority, reproduction steps and attached evidence.

![Jira board](screenshots/jira-board.png)

![SQSDQA-1 detail](screenshots/jira-bug-01-detail.png)

## Project Structure

- [docs/test-plan.md](docs/test-plan.md): test plan
- [test_cases](test_cases): test cases and execution results (Excel, one sheet per module)
- [bug_reports](bug_reports): bug reports
- [screenshots](screenshots): evidence

## Author

Abdulkreem Al-Naqrooz | [LinkedIn](https://www.linkedin.com/in/abdulkreem-al-naqrooz-565189230)