# BUG-02: Checkout accepts a space-only First Name and the receipt has no first name

| Field | Value |
|-------|-------|
| Module | Checkout |
| Severity | Low |
| Priority | Medium |
| Status | Open |
| Environment | Google Chrome 159.0.8154.113, Windows, https://www.saucedemo.com |
| Reported on | 2026-12-27 |
| Test case | CHECKOUT-06 |

**Severity rationale:** Order data is incomplete (no customer first name), but there is no crash, security or financial impact.

## Preconditions
User is logged in as standard_user, at least one product is in the cart,
and the user is on the "Checkout: Your Information" page.

## Steps to Reproduce
1. Open https://www.saucedemo.com
2. Enter "standard_user" in the Username field
3. Enter "secret_sauce" in the Password field
4. Click the Login button
5. Add "Sauce Labs Backpack", "Sauce Labs Bike Light" and "Test.allTheThings() T-Shirt (Red)" to the cart
6. Click the cart icon
7. Click the Checkout button
8. Click the First Name field and press the Space key once (no other characters)
9. Enter "ALnqrooz" in the Last Name field
10. Enter "11621" in the Zip/Postal Code field
11. Click Continue
12. Click Finish, then click "Generate PDF order"

## Expected Result
Checkout is blocked with the message "Error: First Name is required"
(the same message shown when the field is empty).

## Actual Result
The receipt "SHIP TO" line shows only "ALnqrooz," — the first name is missing (a space was entered as the first name).
## Impact
An order can be placed without a customer first name, so the receipt
and shipping information are incomplete.

## Notes
- First Name empty: error is shown.
- First Name = one space: accepted.
The empty-check seems to ignore whitespace (suspected cause, not confirmed).

## Evidence
![Receipt with blank first name](../screenshots/BUG-02-blank-first-name-receipt.png)

[Receipt PDF](../screenshots/BUG-02-blank-first-name-receipt.pdf)