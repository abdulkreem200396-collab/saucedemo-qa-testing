# Test Plan: SauceDemo

## 1. Objective
Verify that the core e-commerce flow (login, browse, cart, checkout)
works correctly and handles invalid input properly.

## 2. Scope (In)
- Login (valid, invalid, locked user)
- Products list, product details, sorting
- Cart (add, remove, continue shopping)
- Checkout (information form, overview, completion)
- Side menu (All Items, About, Logout, Reset App State)
- Dynamic Catalog (Lazy Load, Spinner, Slider)

## 3. Out of Scope
- Performance and load testing
- Security testing
- Mobile / other browsers (Chrome only in this phase)

## 4. Test Types
Functional, Negative, UI, Exploratory, Regression

## 5. Techniques
Equivalence Partitioning, Boundary Value Analysis

## 6. Test Environment
- OS: Windows 11
- Browser: Google Chrome (version: 158.0.8127.108)
- URL: https://www.saucedemo.com
- Test users: standard_user, locked_out_user, problem_user, ...

## 7. Tools
Excel (test cases), Jira (bugs), GitHub (repo)

## 8. Entry / Exit Criteria
- Entry: site reachable, test users working
- Exit: all test cases executed, all bugs documented

## 9. Deliverables
Test plan, test cases, execution report, bug reports