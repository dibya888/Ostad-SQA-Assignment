# QA Practice Lab (QPL): Final Test Report

| | |
|---|---|
| **Project** | QA Practice Lab (QPL) |
| **QA Tester** | Dibya |
| **Execution Date** | 28 December 2026 |
| **Result** | 24 of 25 test cases passed (96%) |
| **Recommendation** | **No-Go** for the form until the invalid email issue is fixed and retested |

## Table of Contents

- [Project Links](#project-links)
- [Test Execution Summary](#test-execution-summary)
- [Story-wise Traceability](#story-wise-traceability)
- [Bug Summary](#bug-summary)
- [Risks and Untested Areas](#risks-and-untested-areas)
- [QA Recommendation](#qa-recommendation)
- [Screenshots](#screenshots)
- [Sample Links](#sample-links)

## Project Links

- [Jira Project](https://ostadassignment.atlassian.net/jira/software/projects/QPL/boards/5/backlog)
- [Epic: QPL-1](https://ostadassignment.atlassian.net/jira/browse/QPL-1)
- [Trello Test Management Board](https://trello.com/b/6rmavXPc/qpl-test-management-dibya)

## Test Execution Summary

A total of **25 test cases** were executed across five user stories.

| Test Type | Count |
|---|---:|
| Positive | 9 |
| Negative | 5 |
| Boundary | 3 |
| Validation | 3 |
| Regression | 5 |
| **Total** | **25** |

| Execution Status | Count |
|---|---:|
| ✅ Passed | 24 |
| ❌ Failed | 1 |
| ⛔ Blocked | 0 |
| 🔁 Retest | 0 |
| **Pass Rate** | **96%** |

## Story-wise Traceability

| Story (Jira) | Test Cases (Trello) | Result | Bug Report |
|---|---|---|---|
| [QPL-2](https://ostadassignment.atlassian.net/jira/browse/QPL-2): User Registration | [TC-01](https://trello.com/c/cRFhuHT7/7-tc-qpl-2-01-successful-registration), [TC-02](https://trello.com/c/RLOQ86e6/8-tc-qpl-2-02-registration-with-empty-required-fields), [TC-03](https://trello.com/c/psgFKJne/9-tc-qpl-2-03-password-minimum-length-validation), [TC-04](https://trello.com/c/2N3Ehvqp/10-tc-qpl-2-04-password-and-confirm-password-mismatch), [TC-05](https://trello.com/c/DWanjT92/11-tc-qpl-2-05-registration-form-regression) | 5 Passed | N/A |
| [QPL-3](https://ostadassignment.atlassian.net/jira/browse/QPL-3): User Login and Logout | [TC-01](https://trello.com/c/9E0NKzcm/12-tc-qpl-3-01-successful-login), [TC-02](https://trello.com/c/qukUnI0I/13-tc-qpld-3-02-login-with-incorrect-password), [TC-03](https://trello.com/c/5fmoWU7I/14-tc-qpld-3-03-login-with-empty-required-fields), [TC-04](https://trello.com/c/HQKGoymf/15-tc-qpld-3-04-successful-logout), [TC-05](https://trello.com/c/YR83vRr8/16-tc-qpld-3-05-login-and-logout-regression) | 5 Passed | N/A |
| [QPL-4](https://ostadassignment.atlassian.net/jira/browse/QPL-4): Practice Form Elements | [TC-01](https://trello.com/c/triCDAvU/17-tc-qpld-4-01-successful-form-submission), [TC-02](https://trello.com/c/gZ6bSnBz/18-tc-qpld-4-02-invalid-email-format-validation), [TC-03](https://trello.com/c/uxVBvq9z/19-tc-qpld-4-03-empty-form-submission-validation), [TC-04](https://trello.com/c/AhUhOUQf/20-tc-qpld-4-04-gender-and-employment-status-selection), [TC-05](https://trello.com/c/Wt32LRNY/21-tc-qpld-4-05-form-elements-and-data-binding-regression) | 4 Passed, 1 Failed | [QPL-7](https://ostadassignment.atlassian.net/jira/browse/QPL-7) |
| [QPL-5](https://ostadassignment.atlassian.net/jira/browse/QPL-5): Web Tables | [TC-01](https://trello.com/c/RCy87eiO/22-tc-qpld-5-01-verify-web-table-headers-and-records), [TC-02](https://trello.com/c/mnBdygj7/23-tc-qpld-5-02-verify-course-and-price-data-accuracy), [TC-03](https://trello.com/c/YFBw56Dn/24-tc-qpld-5-03-verify-zero-price-boundary-value), [TC-04](https://trello.com/c/ZhHvzcVp/25-tc-qpld-5-04-verify-nonexistent-record-is-not-displayed), [TC-05](https://trello.com/c/R7FNBhEo/26-tc-qpld-5-05-fixed-header-table-regression) | 5 Passed | N/A |
| [QPL-6](https://ostadassignment.atlassian.net/jira/browse/QPL-6): Alerts and Frames | [TC-01](https://trello.com/c/KiV9rJwx/27-tc-qpld-6-01-verify-simple-alert), [TC-02](https://trello.com/c/eG0BG2w8/28-tc-qpld-6-02-verify-confirmation-alert-ok-action), [TC-03](https://trello.com/c/5cSFFvOU/29-tc-qpld-6-03-verify-confirmation-alert-cancel-action), [TC-04](https://trello.com/c/mxA46fVB/30-tc-qpld-6-04-verify-embedded-iframe-content), [TC-05](https://trello.com/c/liTEKCaA/31-tc-qpld-6-05-alerts-and-frames-regression) | 5 Passed | N/A |

## Bug Summary

### [QPL-7: Invalid email format is accepted during form submission](https://ostadassignment.atlassian.net/jira/browse/QPL-7)

| | |
|---|---|
| **Related Story** | QPL-4: Practice Form Elements |
| **Failed Test Case** | TC-QPL-4-02: Invalid Email Format Validation |
| **Priority** | High |
| **Actual Result** | The form accepted an invalid email address and allowed successful submission. |
| **Expected Result** | The form should reject an invalid email address and prevent submission. |
| **Evidence** | Screenshot recorded on the failed Trello test case. |

The Jira bug is linked to the related story, and the Trello test case and Jira bug reference each other.

## Risks and Untested Areas

- Testing was performed manually in one recorded browser and operating-system environment.
- Cross-browser and cross-device compatibility were not covered.
- Performance, load and security testing were not covered.
- Invalid email validation remains a confirmed defect.

## QA Recommendation

**No-Go for the form until the invalid email issue is fixed and tested again.**

All other test cases passed. The failed test case needs to be retested after the bug is fixed.

## Screenshots

### Epic

<img width="941" height="425" alt="image" src="https://github.com/user-attachments/assets/52644ba1-73f1-45ae-b6f2-4801fa20b87e" />

### Trello Cards

<img width="941" height="425" alt="image" src="https://github.com/user-attachments/assets/1efaf600-6303-46b6-af0a-f798521b3195" />

<img width="940" height="401" alt="image" src="https://github.com/user-attachments/assets/630871bb-6682-44d1-adb7-adf6635f6349" />

<img width="940" height="402" alt="image" src="https://github.com/user-attachments/assets/0eac31d7-aad8-4b7f-859f-3d10324db720" />

<img width="940" height="395" alt="image" src="https://github.com/user-attachments/assets/cb51b8eb-2823-41a9-8d61-7d0121f4ae63" />

<img width="940" height="400" alt="image" src="https://github.com/user-attachments/assets/ae94cc10-e3bd-41e5-b757-086d719b1b2e" />

<img width="940" height="401" alt="image" src="https://github.com/user-attachments/assets/3183dd60-2e24-4cec-8c8f-33559cd736ca" />

## Sample Links

- [TC-QPL-2-01: Successful Registration](https://trello.com/c/cRFhuHT7/7-tc-qpl-2-01-successful-registration)
- [TC-QPL-2-03: Password Minimum Length Validation](https://trello.com/c/psgFKJne/9-tc-qpl-2-03-password-minimum-length-validation)
- [TC-QPL-4-02: Invalid Email Format Validation](https://trello.com/c/gZ6bSnBz/18-tc-qpl-4-02-invalid-email-format-validation)
- [Jira Bug: QPL-7](https://ostadassignment.atlassian.net/browse/QPL-7)
