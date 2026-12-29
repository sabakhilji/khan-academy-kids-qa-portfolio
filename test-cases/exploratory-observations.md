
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


---

## Observation 3: Completed Activity Reopened

**Area:** Activity Progress and Completion Status

**Observation:**
When a previously completed letter-tracing activity was reopened, the exercise started from the beginning. The learner could repeat the activity. After exiting without completing it again, the green completion tick remained visible in the Library.

**Expected Behaviour to Investigate:**
Determine whether the application intentionally retains the original completion status when a learner repeats but does not complete an activity again.

**Actual Behaviour:**
The original completion indicator remained visible despite the repeated activity being left incomplete.

**Classification:** Progress tracking and usability observation

**Status:** No confirmed defect.


**Status:** Further investigation needed. Intended orientation behaviour not confirmed.

---

## Observation 4: Audio When Device Is Muted

**Area:** Audio and User Feedback

**Observation:**
When device media volume was set to zero, the letter-tracing activity continued functioning normally. However, the application did not display any message or visual indication informing the user that the device was muted.

**Expected Behaviour to Investigate:**
Consider whether visual feedback could help young learners understand when audio is unavailable because their device is muted.

**Actual Behaviour:**
The activity continued without sound or additional visual feedback.

**Classification:** Usability observation – Audio feedback

### 5. Offline Mode and Network Disconnection

**Observation:** When the internet connection was disabled, the app provided verbal guidance explaining that Wi-Fi or internet was unavailable. The Library remained accessible, and an "Offline" indicator was highlighted on the Library page.

**Category:** Network connectivity and offline usability

**Result:** Positive observation – The app provided audio and visual feedback and allowed access to the Library while offline.

**Status:** No confirmed defect.
