---
url: https://kaneai-playground.lambdatest.io
---

# Scenario 2 - Secrets and Replay

## Test Metadata
- **Test ID:** S2-AUTH-001
- **Priority:** Critical
- **Type:** Secret variable / Cached replay
- **Precondition:** KaneAI Playground accessible; form fields are clear
- **Data:** Dummy values only

## Objective
Submit the Playground form using reusable variables and a masked secret, then
verify that the execution can be replayed through the cache.

## Data
- `tester_email`: {{tester_email}}
- `tester_secret`: {{tester_secret}} (secret; never include it in evidence)

## Precondition
Open the KaneAI Playground and ensure the form is visible.
Start with both form fields cleared and do not use a real account password.

## Open Playground
@import ../helpers/open_playground.md

## Fill Form
Reload or return to the main https://kaneai-playground.lambdatest.io page.
Locate the Playground form and make sure it is visible.
Fill the email field with {{tester_email}}.
Fill the password field with {{tester_secret}}.
Verify that the secret is masked or redacted in evidence.

## Submit Form
Click the Submit button once.
Wait for the form submission response or success confirmation.

## Validate Submission
Verify that the success confirmation appears.
Verify that the confirmation is associated with the submitted email field,
if the application displays that value.

## Replay
Run the identical test command without editing the test or variables.
Verify that Test Manager reports cached replay and that all 4 recording steps
complete successfully.

## Expected Result
The valid submission succeeds. Secret values remain masked, and cached replay
completes with no author decisions.

## Pass Criteria
- Email and password accept the configured dummy values.
- Secret evidence is masked and never printed in plain text.
- Success confirmation appears after Submit.
- The repeated run reuses cache and completes 4/4 recorded steps.

## Failure Criteria
- Dummy secret is exposed in test evidence.
- Form submission fails or an error dialog remains visible.
- Replay performs author decisions instead of replay decisions.
