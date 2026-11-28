---
mode: testing
max_steps: 30
timeout: 300
variables: {}
---

# Verify validation error for email missing the '@' symbol

## Step 1
Verify validation error for email missing the '@' symbol

This test verifies that the form displays an appropriate validation error and prevents submission when an email address without an '@' symbol is entered.

Attempt to log in with 'invalid-email.com' / 'password123'.
Verify that the user remains on the login page.
