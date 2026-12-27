# BUG-01: Checkout can be completed with an empty cart

| Field | Value |
|-------|-------|
| Module | Cart / Checkout |
| Severity | Medium |
| Priority | Medium |
| Status | Open |
| Environment | Google Chrome 159.0.8154.113, Windows, https://www.saucedemo.com |
| Reported on | 2026-12-27|
| Test case | CART-07 |

## Preconditions
User is logged in as standard_user and the cart is empty
(use "Reset App State" to make sure).

## Steps to Reproduce
1. Open https://www.saucedemo.com
2. Log in as standard_user / secret_sauce
Click the menu icon and click "Reset App State" to make sure the cart is empty.
4. Click the cart icon
5. Click the "Checkout" button
6. Fill First Name, Last Name and Postal Code, then click "Continue"
7. Observe the "Checkout: Overview" page
8. Click the "Finish" button
9. Observe the page

## Expected Result
Checkout is blocked when the cart is empty (button disabled or an error
message is shown).

## Actual Result
The user moves to "Checkout: Your Information" and then to "Checkout:
Overview" with Item total $0, Tax $0.00, Total $0.00. The "Finish" button
is enabled.

## Impact
An order with no items and a $0 total can be placed.

## Evidence
![Overview with empty cart](../screenshots/BUG-01-empty-cart-checkout-overview.png)