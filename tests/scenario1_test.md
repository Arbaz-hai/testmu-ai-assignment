---
url: https://kaneai-playground.lambdatest.io
---

# Scenario 1 - Dynamic Values

## Test Metadata
- **Test ID:** S1-DYN-001
- **Priority:** High
- **Type:** End-to-end UI / Dynamic assertion
- **Precondition:** KaneAI Playground accessible; five-step walkthrough available
- **Owner:** QA Automation

## Objective
Complete the guided walkthrough and prove that a runtime-generated message can
be extracted, stored, reused, and asserted without hardcoding the message.

## Precondition
Open the KaneAI Playground in a desktop browser. The walkthrough and five
guided steps must be available.
The browser must use a viewport wide enough to show the walkthrough panel.

## Open Playground
@import ../helpers/open_playground.md

## Start Walkthrough
Open the guided walkthrough named "Let's Automate a Flow using Natural language".
Wait until Step 1 is visible before continuing.

## Complete Walkthrough
Complete all five guided steps successfully.
Do not skip, dismiss, or manually infer any walkthrough step.

## Extract Runtime Value
Extract the completion message displayed by the page and store it in a runtime
variable named completion_message. Do not hardcode its value.
Trim surrounding whitespace while preserving the displayed text.

## Reuse Runtime Value
Use the stored completion_message variable to verify that the displayed
completion message matches the extracted value.
The verification must compare the runtime variable, not a copied literal.

## Multiple Assertions
Verify that the current URL belongs to the KaneAI Playground.
Verify that the page title contains "KaneAI" or "Kane AI".
Visually verify that the walkthrough completion confirmation is displayed.
Confirm that no previous step is left unresolved or marked as failed.

## Expected Result
All walkthrough steps complete successfully. The runtime value is preserved,
both page assertions pass, and the visual confirmation remains visible.

## Pass Criteria
- Runtime variable is present, non-empty, and was generated during execution.
- Reused value exactly matches the captured completion message.
- Final URL belongs to `kaneai-playground.lambdatest.io`.
- Page title contains `KaneAI` or `Kane AI`.
- Visual completion confirmation is visible at test end.

## Failure Criteria
- The walkthrough cannot be opened or any step fails.
- A hardcoded completion message is used.
- URL or title differs from the observed Playground application.
- Completion confirmation is absent or hidden.
