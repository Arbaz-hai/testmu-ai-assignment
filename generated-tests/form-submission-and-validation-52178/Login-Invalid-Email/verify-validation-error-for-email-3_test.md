---
mode: testing
max_steps: 30
timeout: 300
variables: {}
---

# Verify validation error for email missing the local part

## Step 1
Verify validation error for email missing the local part

This test verifies that the form displays an appropriate validation error and prevents submission when an email address is missing the local part (e.g., '@example.com').

Log in with '@example.com' / 'password123'.
Verify that the user remains on the login page.
