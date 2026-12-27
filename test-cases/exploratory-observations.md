
# Exploratory Testing Observations

**Application:** Khan Academy Kids  
**Platform:** Android  
**Device:** Samsung Galaxy S25

## Observation 1: Letter Tracing Guidance

**Area:** English Letter-Drawing Activity

**Observation:**
The activity displays a letter-tracing path and waits for the learner to trace it correctly. When tracing is interrupted midway, the application does not display additional hints or guidance. Tapping the character prompts the learner to trace again.

**Expected Behaviour to Investigate:**
Consider whether additional visual or audio guidance could help young learners understand how to complete the tracing activity.

**Actual Behaviour:**
The application waits for the learner to complete the tracing interaction and allows another attempt by tapping the character.

**Classification:** Usability observation – Further investigation needed

**Status:** No confirmed defect.

---

## Observation 2: Screen Orientation

**Area:** Application Compatibility – Android

**Device:** Samsung Galaxy S25

**Observation:**
The application functioned only in landscape orientation during testing. It did not function in portrait orientation.

**Impact to Investigate:**
Users holding their devices in portrait orientation may initially find the application difficult to use.

**Classification:** Compatibility and usability observation

**Status:** Further investigation needed. Intended orientation behaviour not confirmed.
