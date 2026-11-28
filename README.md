# Kane CLI - KaneAI Playground QA Assignment

<div align="center">

![TestMu AI](screenshots/scenario2-test-manager-result.png)

**Natural-language browser automation, AI-generated test coverage, cached
replay, and DevTools validation for the KaneAI Playground**

</div>

## Table of Contents

- [Assignment Summary](#assignment-summary)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Environment Setup](#environment-setup)
- [Secure Test Configuration](#secure-test-configuration)
- [Reusable Helpers](#reusable-helpers)
- [Test Scenarios](#test-scenarios)
- [AI-Generated Test Suite](#ai-generated-test-suite)
- [Execution Evidence](#execution-evidence)
- [Running the Project](#running-the-project)
- [Quality Gates](#quality-gates)
- [Live Application Findings](#live-application-findings)
- [Submission Checklist](#submission-checklist)

## Assignment Summary

This repository contains an end-to-end QA automation assignment for
[KaneAI Playground](https://kaneai-playground.lambdatest.io). Kane CLI is used
to express browser interactions in natural-language Markdown and record results
in TestMu AI Test Manager.

The project demonstrates:

- Dynamic runtime value extraction and reuse
- Multiple assertion types: URL, title, text and visual state
- Masked secret variables
- Reusable Markdown setup and validation modules
- Cached replay verification
- Empty and valid form submission paths
- Network and browser console assertions
- AI-generated positive, negative and edge test coverage
- Suite refinement with partial-form validation

## Technology Stack

| Component | Purpose |
|---|---|
| Kane CLI | Natural-language browser test authoring and execution |
| TestMu AI Test Manager | Test evidence, recordings and shareable results |
| Markdown | Human-readable test specifications |
| KaneAI Playground | System under test |
| Node.js | Kane CLI runtime |
| Git and GitHub | Source control and submission |

## Repository Structure

```text
kane-ai-assignment/
├── helpers/
│   ├── open_playground.md
│   ├── assert_dialog.md
│   ├── close_validation_dialog.md
│   ├── fill_valid_form.md
│   └── assert_devtools.md
├── tests/
│   ├── scenario1_test.md
│   ├── scenario2_test.md
│   ├── scenario3_test.md
│   ├── output-scenario1/
│   ├── output-scenario2/
│   └── output-scenario3/
├── generated-tests/
│   └── form-submission-and-validation-52178/
├── screenshots/
│   ├── scenario1-test-manager-result.png
│   ├── scenario2-test-manager-result.png
│   └── scenario3-test-manager-result.png
├── variables.example.json
├── .gitignore
└── README.md
```

Execution internals and raw TestMu evidence are excluded from Git to keep the
repository portable and free of sensitive runtime artifacts.

## Environment Setup

### Prerequisites

- Node.js 18 or later
- Kane CLI
- A TestMu AI account
- Git

### Installation

```powershell
node --version
npm install -g @testmuai/kane-cli
kane-cli --version
kane-cli login
kane-cli whoami
```

Complete browser authentication when prompted. Confirm the active account
before execution.

## Secure Test Configuration

Create a local variable file from the checked-in example:

```powershell
Copy-Item variables.example.json variables.local.json
```

Configure only dummy testing values. Never use a real account password or
credential.

```json
{
  "tester_name": {
    "value": "Test User"
  },
  "tester_email": {
    "value": "tester@example.com"
  },
  "tester_secret": {
    "value": "DemoPassword123!",
    "secret": true
  }
}
```

`variables.local.json`, `.env` files, raw evidence, cache internals, logs and
temporary files are excluded through `.gitignore`.

## Reusable Helpers

| Helper | Responsibility |
|---|---|
| `open_playground.md` | Navigate, wait for readiness and verify a clean application state |
| `assert_dialog.md` | Assert exact live validation title and message |
| `close_validation_dialog.md` | Close the modal and verify that it disappears |
| `fill_valid_form.md` | Populate required fields using secure variables |
| `assert_devtools.md` | Assert zero 5xx responses and zero console errors |

Scenario files import these modules using Kane CLI `@import` directives. This
reduces duplication and keeps shared behavior consistent across executions.

## Test Scenarios

### Scenario 1 - Dynamic Values

**Test ID:** `S1-DYN-001`

The test opens the guided workflow, completes all five steps, extracts the
runtime completion message, stores it in `completion_message`, and reuses that
variable for verification.

Additional assertions validate:

- The final URL belongs to the KaneAI Playground
- The page title contains KaneAI or Kane AI
- The completion confirmation remains visually visible
- No walkthrough step remains unresolved

### Scenario 2 - Secrets and Replay

**Test ID:** `S2-AUTH-001`

This scenario validates a successful form submission using reusable variables:

- Email: `{{tester_email}}`
- Secret password: `{{tester_secret}}`

The first run creates cached recordings. The identical test is run again to
confirm replay behavior. Recorded replay evidence shows `4/4` replayed steps,
`4` replay decisions and `0` author decisions.

### Scenario 3 - Validation and DevTools

**Test ID:** `S3-DEV-001`

This scenario covers the complete negative-to-positive form flow:

1. Submit with all required fields empty
2. Verify `Required Fields Missing`
3. Verify `Please enter both email and password.`
4. Close the validation dialog
5. Enter valid dummy credentials
6. Submit successfully
7. Verify no HTTP `5xx` response
8. Verify no browser console error

## AI-Generated Test Suite

AI generation request: `52178`

Initial coverage includes:

- Valid form submission
- Empty form submission
- Invalid email formats
- Missing required fields
- Success confirmation

The suite was refined with a partial-form submission test. This edge case proves
that submission is blocked when only some required fields contain valid values.

Saved suite:

```text
generated-tests/form-submission-and-validation-52178/
```

## Execution Evidence

| Test ID | Test | Status | Duration | Test Manager |
|---|---|---|---:|---|
| `S1-DYN-001` | Dynamic values and multiple assertions | Passed | 172 s | [Open share result](https://test-manager.lambdatest.com/projects/01M8EWYRSXDRGA2A6S3DZVQ0CW/test-cases/01M8GSAV922B9KX9BVXFQD5WKE/dashboard/share/US_4EH638NHYQQAWXUTD8NHHJRCN69XCMO5QYQH1CBZJCKDVIL9KADQIDL23M7VVJWR?type=summary&agentView=true&fqdn=summary-page) |
| `S2-AUTH-001` | Secret variables and valid submission | Passed | 123 s | [Open share result](https://test-manager.lambdatest.com/projects/01M8EWYRSXDRGA2A6S3DZVQ0CW/test-cases/01M8GSMDT4788VDE0G59BKS7R4/dashboard/share/US_I0W8QXU25KT1LDYU18ERKQVQL8G9XUAH2YCQW62UP17A5EWIWZ9HOXDSGQNTDAG8?type=summary&agentView=true&fqdn=summary-page) |
| `S2-AUTH-001-R1` | Cached replay | Passed | — | 4/4 replayed; 4 replay decisions; 0 author decisions |
| `S3-DEV-001` | Validation and DevTools assertions | Passed | 174 s | [Open share result](https://test-manager.lambdatest.com/projects/01M8EWYRSXDRGA2A6S3DZVQ0CW/test-cases/01M8GT5645CC0BV72RSB4WKPTG/dashboard/share/US_0KCSRS2N2M9VQH1J4PV1WEW5TA0XXYLTGKZDA8TZIKA7HGGTL3HWTXC6607PX9DG2?type=summary&agentView=true&fqdn=summary-page) |
| `GEN-52178` | Generated and refined form suite | Passed | — | [Open share result](https://test-manager.lambdatest.com/projects/01M8EWYRSXDRGA2A6S3DZVQ0CW/test-cases/01M8GTWYZNZMFRXK2Y328D3SM0/dashboard/share/US_SXWHMGSOEUDCOYC6UB8VBIUP1AQ3PLMLSTR92J7KM57QM3SWXZIMLMXCFDL5QPV2?type=summary&agentView=true&fqdn=summary-page) |

### Scenario 1 Evidence

![Scenario 1 Test Manager result](screenshots/scenario1-test-manager-result.png)

### Scenario 2 Evidence

![Scenario 2 Test Manager result](screenshots/scenario2-test-manager-result.png)

### Scenario 3 Evidence

![Scenario 3 Test Manager result](screenshots/scenario3-test-manager-result.png)

## Running the Project

```powershell
kane-cli testmd run tests/scenario1_test.md --variables-file variables.local.json
kane-cli testmd run tests/scenario2_test.md --variables-file variables.local.json
kane-cli testmd run tests/scenario3_test.md --variables-file variables.local.json
```

Repeat Scenario 2 without changing its file or variables to verify cache reuse.

## Quality Gates

| Quality Gate | Requirement |
|---|---|
| Functional | Every required step passes |
| Dynamic | Runtime values are extracted, not hardcoded |
| Security | Secrets remain masked in evidence |
| Replay | Second Scenario 2 run uses cached execution |
| Validation | Empty submission remains blocked |
| Network | Zero HTTP 500-599 responses |
| Console | Zero browser console errors |
| Traceability | Every scenario has an ID, evidence and share link |

## Live Application Findings

The assignment specification uses a generic validation message. The live
Playground currently displays:

- **Title:** `Required Fields Missing`
- **Message:** `Please enter both email and password.`

Scenario 3 asserts the observed live text rather than relying on the generic
placeholder text from the assignment brief.

## Submission Checklist

- [x] Kane CLI installed and authenticated
- [x] Scenario 1 dynamic assertions passed
- [x] Scenario 2 secret variable submission passed
- [x] Scenario 2 cached replay verified
- [x] Scenario 3 validation and DevTools assertions passed
- [x] AI test suite generated and refined
- [x] Generated suite saved and executed
- [x] Execution links recorded
- [x] Three Test Manager evidence images included
- [x] Sensitive local variables excluded from Git
