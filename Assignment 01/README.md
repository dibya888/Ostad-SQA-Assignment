# ProtoShop Form: QA Testing

QA execution report for the [ProtoShop Form Practice page](https://qapracticelabs.com/protoshop), tested against its Software Requirements Specification (SRS).

| | |
|---|---|
| **Project Key** | PFPQT |
| **Epic** | PFPQT-1: ProtoShop Form Practice - QA Testing |
| **Test Site** | https://qapracticelabs.com/protoshop |
| **SRS** | QA Practice Lab Public Practice Module |
| **SRS Date** | 15 December 2026 |
| **Test Execution Date** | 26 December 2026 |
| **Status** | Testing completed, defects identified and reported |

## Table of Contents

- [Objective](#objective)
- [Testing Scope](#testing-scope)
- [Testing Approach](#testing-approach)
- [Test Execution Summary](#test-execution-summary)
- [Defects](#defects)
- [Skipped Test Case](#skipped-test-case)
- [Passed Test Cases](#passed-test-cases)
- [Conclusion](#conclusion)
- [Deliverables](#deliverables)
- [Jira Project](#jira-project)

## Objective

Validate the ProtoShop Form Practice page against the supplied SRS, covering functional requirements FR-01 through FR-10 and the applicable non-functional requirements.

## Testing Scope

- Page accessibility without login
- Name field validation and input restrictions
- Email format and length validation
- Password length and complexity validation
- Ice Cream checkbox functionality
- Gender selection and default value
- Employment Status selection and disabled option behavior
- Date of Birth validation and age restrictions
- Form submission and success message behavior
- Two-way Name data binding

## Testing Approach

- Functional Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Usability Testing
- Accessibility Testing
- Security-related Validation

## Test Execution Summary

| Result | Total | Percentage |
|---|---:|---:|
| ✅ Passed | 19 | 59.38% |
| ❌ Failed | 12 | 37.50% |
| ⏭️ Skipped | 1 | 3.12% |
| **Total** | **32** | **100%** |

A total of 32 test cases were dispositioned: 31 were executed and 1 (TC_027) was skipped.

## Defects

| Test Case | Bug ID | Defect Summary |
|---|---|---|
| TC_004 | BR_001 | Name field accepts more than 50 characters. |
| TC_005 | BR_002 | Name field accepts numbers and unsupported special characters. |
| TC_006 | BR_003 | Name field does not trim leading and trailing spaces. |
| TC_009 | BR_004 | Email field accepts invalid email formats. |
| TC_010 | BR_005 | Email field accepts more than 100 characters. |
| TC_013 | BR_006 | Password field does not enforce 8–20 character length. |
| TC_014 | BR_007 | Password field does not enforce letter and digit requirements. |
| TC_021 | BR_008 | Employment Status does not have Student selected by default. |
| TC_024 | BR_009 | Date of Birth accepts dates before 1900 when entered manually. |
| TC_025 | BR_010 | Date of Birth accepts future dates. |
| TC_026 | BR_011 | Date of Birth accepts users below 13 years of age. |
| TC_030 | BR_012 | Form allows submission with missing required fields. |

**Total bugs reported: 12.** All bugs are documented in Jira and linked to their relevant requirements and test cases.

## Skipped Test Case

**TC_027** was skipped because it duplicated the coverage of TC_024, which already verified manual entry of a date earlier than 1900. The related defect is documented under BR_009.

## Passed Test Cases

TC_001, TC_002, TC_003, TC_007, TC_008, TC_011, TC_012, TC_015, TC_016, TC_017, TC_018, TC_019, TC_020, TC_022, TC_023, TC_028, TC_029, TC_031, TC_032

## Conclusion

Testing identified 12 defects across multiple functional areas, particularly input validation, password restrictions, Date of Birth validation, default selection and form submission.

Although 19 test cases passed, the application **does not fully comply** with the supplied SRS. It should undergo defect fixing and regression testing before being considered compliant.

## Deliverables

- 1 Jira Epic
- 10 requirement-based Jira Stories
- 32 Jira Test Case Tasks
- 12 Jira Bug Reports
- Consolidated QA Execution Summary

## Jira Project

[View the PFPQT project in Jira](https://ostadassignment.atlassian.net/jira/software/projects/PFPQT/list?jql=project%20%3D%20%22PFPQT%22%20and%20status%20IN%20(Done%2C%20%22In%20Progress%22%2C%20%22To%20Do%22)%20and%20statusCategoryChangedDate%20%3E%3D%20-2w%0AORDER%20BY%20key%20ASC)
