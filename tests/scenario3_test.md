---
url: https://kaneai-playground.lambdatest.io
---

# Scenario 3 - DevTools Assertions

## Open Playground
@import ../helpers/open_playground.md

## Submit Empty Form
Reload or return to the main https://kaneai-playground.lambdatest.io page.
Locate the Playground form and make sure it is visible.
Leave all fields empty.
Click Submit.

## Validate Error Dialog Title
While the validation dialog is open, verify that the dialog title is
"Required Fields Missing".

## Validate Error Dialog Message
While the validation dialog is still open, verify that the dialog message is
"Please enter both email and password."

## Close Error Dialog
Click OK to close the validation dialog.

## Fill Required Fields
Fill the email field with {{tester_email}}.
Fill the password field with {{tester_secret}}.

## Submit Valid Form
Click Submit and verify that the success confirmation appears.

## Network Assertion
Using the DevTools network records, verify that no network or API request
during this test returned a 5xx HTTP status code.

## Console Assertion
Using the DevTools console records, verify that no browser console errors
occurred during this test.
