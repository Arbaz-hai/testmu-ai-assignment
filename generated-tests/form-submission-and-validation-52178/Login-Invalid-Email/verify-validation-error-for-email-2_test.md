---
mode: testing
max_steps: 30
timeout: 300
variables: {}
---

# Verify validation error for email missing the domain

## Step 1
Verify validation error for email missing the domain

This test verifies that the form displays an appropriate validation error and prevents submission when an email address is missing the domain part (e.g., 'user@').

Attempt to log in with email 'user@' and password 'password123'.
Verify that the user remains on the login page.
