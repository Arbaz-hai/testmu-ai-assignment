---
url: https://kaneai-playground.lambdatest.io
---

# Scenario 3 - DevTools Assertions

## Test Metadata
- **Test ID:** S3-DEV-001
- **Priority:** Critical
- **Type:** Negative UI / Positive UI / DevTools
- **Precondition:** KaneAI Playground accessible; form fields are clear
- **Data:** Dummy email and secret only

## Objective
Verify empty-form validation, valid-form submission, network health, and
browser console health in one end-to-end test.

## Data
- `tester_email`: {{tester_email}}
- `tester_secret`: {{tester_secret}} (secret)

## Precondition
Open the KaneAI Playground and ensure the form is visible.
Start with both form fields cleared.

## Open Playground
@import ../helpers/open_playground.md

## Submit Empty Form
Reload or return to the main https://kaneai-playground.lambdatest.io page.
Locate the Playground form and make sure it is visible.
Leave all fields empty.
Click Submit once.
Wait for the validation dialog to become visible.

## Validate Error Dialog Title
@import ../helpers/assert_dialog.md

## Close Error Dialog
@import ../helpers/close_validation_dialog.md

## Fill Required Fields
@import ../helpers/fill_valid_form.md

## Submit Valid Form
Click Submit once and verify that the success confirmation appears.
Ensure the confirmation is not the prior validation dialog.

## Network Assertion
@import ../helpers/assert_devtools.md

## Expected Result
The empty form is rejected with the exact title and message. A valid submission
succeeds. The test records zero 5xx network responses and zero console errors.

## Pass Criteria
| Check | Expected result |
|---|---|
| Empty submission | Rejected; validation dialog is displayed |
| Dialog title | `Required Fields Missing` |
| Dialog message | `Please enter both email and password.` |
| Valid submission | Success confirmation is displayed |
| Network responses | 0 status codes in the 500-599 range |
| Console | 0 browser error entries |

## Failure Criteria
- Submission occurs without required values.
- Dialog title or message differs from the live UI text.
- Success confirmation appears for the empty form.
- Any 5xx response or browser console error is recorded.
