# Requirements Analysis – Khan Academy Kids

## 1. Purpose

This document identifies application behavior and candidate requirements for the Khan Academy Kids QA portfolio project.

This is an independent manual testing exercise. These requirements are derived from public product information and exploratory observations. They are not official internal Khan Academy requirements.

## 2. Scope

The initial testing scope focuses on:

- Application launch
- Home screen
- English letter-drawing activities
- Audio and pronunciation
- Correct and incorrect responses
- Retry behavior
- Activity completion and progression
- Application reopening
- Screen orientation

## 3. Candidate Functional Requirements

| Requirement ID | Feature | Candidate Requirement | Priority | Status |
|---|---|---|---|---|
| REQ-001 | Application Launch | The application should launch successfully on a supported Android device. | High | Initial observation passed |
| REQ-002 | Home Screen | The home screen should display its available learning content and navigation options. | High | Initial observation passed  |
| REQ-003 | Letter Drawing | The user should be able to interact with an English letter-drawing activity. | High | Activity opened; further testing required |
| REQ-004 | Audio | The activity should provide audio for relevant learning content where available. | High | Initial audio check passed |
| REQ-005 | Correct Response | The activity should provide appropriate feedback when the user completes a task correctly. | High | Not tested |
| REQ-006 | Incorrect Response | The activity should provide appropriate feedback when the user gives an incorrect response. | High | Not tested |
| REQ-007 | Retry | The user should have an appropriate way to retry an activity when retrying is supported. | Medium | Not tested |
| REQ-008 | Progression | The application should handle activity completion and progression appropriately. | High | Not tested |
| REQ-009 | Progress Saving | The application should handle learning progress appropriately when an activity is exited and reopened. | Medium | Yes |
| REQ-010 | Orientation | The application should behave consistently with its intended supported screen orientation. | Medium | Needs investigation |

## 4. Non-Functional Testing Areas

| ID | Testing Area | What to Investigate |
|---|---|---|
| NFR-001 | Usability | Are instructions and interactions understandable for young learners? |
| NFR-002 | Audio Quality | Is spoken audio clear and does it play consistently? |
| NFR-003 | Visual Quality | Are images, animations and text displayed correctly? |
| NFR-004 | Compatibility | Does the application work correctly on supported Android devices? |
| NFR-005 | Accessibility | Can users understand and interact with the learning activities using available accessibility features? |

## 5. Requirement Questions and Assumptions

The following behaviors require further exploration:

1. What feedback is displayed after an incorrect response?
2. Can the learner retry a letter-drawing activity?
3. Does the application provide hints?
4. Can audio be replayed?
5. Is landscape orientation required or is portrait orientation supported?

These questions must be investigated before treating assumptions as confirmed requirements.

## 6. Requirement Traceability

Each candidate requirement will eventually be linked to one or more test cases.

Example:

| Requirement ID | Related Test Case | Test Status |
|---|---|---|
| REQ-001 | TC-001 | Pass |
| REQ-003 | TC-002 | In Progress |
| REQ-004 | TC-003 | Pass – Initial Check |
| REQ-005 | TC-004 | Not Tested |


## 7. Important Notes

- Candidate requirements must be validated through further exploration.
- Expected results should not be invented when application behavior is unknown.
- Unverified behavior must be labelled as an assumption or open question.
- Testing is currently limited to an Android device.
- iOS and Chromebook compatibility have not been tested.

## 8. Current Status

Phase: Requirements Analysis
Status: Initial draft
Next activity: Validate candidate requirements and create detailed manual test cases.

**Phase:** Requirements Analysis  
**Status:** Initial draft  
**Next activity:** Validate candidate requirements and create detailed manual test cases.
