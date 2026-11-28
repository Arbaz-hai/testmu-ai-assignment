---
mode: testing
max_steps: 30
timeout: 300
variables: {}
---

# Attempt to submit the form with empty fields and verify error

## Step 1
Attempt to submit the form with empty fields and verify error

Verifies that submitting the form with both email and password fields empty displays the 'Required Fields Missing' error message.

Submit the form under the 'Step 4 Enter login details and submit' section with both Email and Password fields empty.
Verify the text within the alert dialog.
Click the OK button on the alert dialog.
