# BUG-03: Checkout accepts a numeric-only First Name (no input validation)

| Field | Value |
|-------|-------|
| Module | Checkout |
| Severity | Low |
| Priority | Low |
| Status | Open (suggestion) |
| Environment | Google Chrome 159.0.8154.113, Windows, https://www.saucedemo.com |
| Reported on | 2026-12-27 |
| Test case | CHECKOUT-07 |

**Severity rationale:** No crash or financial impact. Expected behavior is an assumption (no requirements document), so this is reported as a validation improvement.

## Preconditions
User is logged in as standard_user, at least one product is in the cart,
and the user is on the "Checkout: Your Information" page.

## Steps to Reproduce
1. Open https://www.saucedemo.com
2. Log in as standard_user / secret_sauce
3. Add "Sauce Labs Backpack" to the cart
4. Click the cart icon, then click "Checkout"
5. Enter "123" in the First Name field
6. Enter "Alnaqrooz" in the Last Name field
7. Enter "11621" in the Zip/Postal Code field
8. Click Continue

## Expected Result
A validation error is shown, because a first name is not expected to
contain only digits (assumption, not documented).

## Actual Result
The form is accepted and the user moves to "Checkout: Overview".

## Notes
- Related observation: a 200-character First Name is also accepted (no maximum length), see CHECKOUT-09.
- Letters in the Zip/Postal Code are accepted, which is reasonable because many countries use alphanumeric postal codes (CHECKOUT-08).

## Evidence
![Overview after submitting a numeric first name](../screenshots/BUG-03-numeric-first-name-overview.png)

[Receipt PDF](../screenshots/BUG-03-numeric-first-name-overview.pdf)