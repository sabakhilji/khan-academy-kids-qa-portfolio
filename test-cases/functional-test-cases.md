
# Functional Test Cases – Khan Academy Kids

**Platform:** Android  
**Device:** Samsung Galaxy S25  
**Application:** Khan Academy Kids  
**Test Type:** Manual Functional Testing  
**Status:** Not Run

## Test Case 1: Open English Letter-Drawing Activity

**Test Case ID:** TC-FUNC-001

**Objective:** Verify that the user can open the English letter-drawing activity.

**Preconditions:** The application is installed and launched.

**Steps:**
1. Navigate to the English learning section.
2. Locate the letter-drawing activity.
3. Tap the activity to open it.

**Expected Result:** The activity opens successfully and displays the letter-drawing exercise.

**Actual Result:** The English letter-drawing activity opened successfully and displayed the exercise.

**Status:** Pass

---

## Test Case 2: Check Audio Playback

**Test Case ID:** TC-FUNC-002

**Objective:** Verify that audio plays during the letter-drawing activity.

**Steps:**
1. Open the letter-drawing activity.
2. Tap the audio or pronunciation control, if available.
3. Listen to the audio.

**Expected Result:** The audio plays clearly and corresponds to the learning activity.

**Actual Result:** Audio worked during the letter-drawing activity.

**Status:** Pass

---

## Test Case 3: Complete a Correct Letter-Drawing Attempt

**Test Case ID:** TC-FUNC-003

**Objective:** Verify the activity's response to a correct letter-drawing attempt.

**Steps:**
1. Open the letter-drawing activity.
2. Follow the on-screen instructions.
3. Draw the requested letter correctly.
4. Observe the application's response.

**Expected Result:** The application recognizes or accepts the correct attempt and provides appropriate feedback.

**Actual Result:** The application correctly recognized the letter, provided positive feedback, and automatically moved to the next activity.

**Status:** Pass

---

## Test Case 4: Submit an Incorrect Letter-Drawing Attempt

**Test Case ID:** TC-FUNC-004

**Objective:** Verify how the activity responds to an incorrect attempt.

**Steps:**
1. Open the letter-drawing activity.
2. Draw a clearly incorrect letter or shape.
3. Submit the attempt, if required.
4. Observe the application's response.

**Expected Result:** The application handles the incorrect attempt appropriately and provides feedback or guidance.

**Actual Result:** The activity displayed a letter-tracing path and waited for the user to trace it correctly. The interaction made it difficult to submit an incorrect attempt. No additional instructional cues were observed explaining how to complete the tracing activity.

**Status:** Blocked – Incorrect attempt could not be performed.

---

## Test Case 5: Retry After an Incorrect Attempt

**Test Case ID:** TC-FUNC-005

**Objective:** Verify whether the user can retry after an incorrect attempt.

**Steps:**
1. Open the letter-drawing activity.
2. Submit an incorrect attempt.
3. Look for an opportunity to try again.
4. Attempt the letter again.

**Expected Result:** If retry is supported, the user can attempt the activity again without an application error.

**Actual Result:** When tracing was stopped midway, the application waited without displaying hints or additional feedback. Tapping the character prompted the user to trace it again.
**Status:** Pass – Observed retry interaction



---

## Test Case 6: Verify Activity Progression

**Test Case ID:** TC-FUNC-006

**Objective:** Verify that the application moves to the next activity after successful completion.

**Steps:**
1. Open the English letter-drawing activity.
2. Complete the displayed letter correctly.
3. Observe the transition to the next activity.
4. Check whether the next activity loads correctly.

**Expected Result:** The application moves to the next activity and displays the appropriate learning content without interruption.

**Actual Result:** After successfully completing the letter-tracing activity, the application automatically returned to the Library. The completed activity displayed a green tick mark, indicating successful completion.

**Status:** Pass


---

## Test Case 7: Verify Completed Activity Status

**Test Case ID:** TC-FUNC-007

**Objective:** Verify that the completed activity displays its completion status when revisiting the Library.

**Steps:**
1. Complete a letter-tracing activity.
2. Return to the Library.
3. Locate the completed activity.
4. Check whether the green tick is displayed.
5. Navigate away from the Library.
6. Return to the Library and check the activity again.

**Expected Result:** The completed activity should continue displaying its completion indicator when revisiting the Library, if progress is saved.

**Actual Result:** The green tick remained visible on the completed activity after navigating away from the activity and Library and returning to the Library.

**Status:** Pass
---

## Test Case 8: Verify Progress After Application Reopening

**Test Case ID:** TC-FUNC-008

**Objective:** Verify whether completed activity progress persists after closing and reopening the application.

**Steps:**
1. Complete a letter-tracing activity.
2. Confirm that the green tick appears in the Library.
3. Completely close the application.
4. Reopen Khan Academy Kids.
5. Navigate to the Library.
6. Check the completion indicator.

**Expected Result:** The completed activity should continue displaying its green tick after reopening the application.

**Actual Result:** After completely closing and reopening the application, the previously completed activity still displayed its green tick in the Library.

**Status:** Pass

---

## Test Case 9: Verify Screen Orientation

**Test Case ID:** TC-FUNC-009

**Objective:** Verify application behaviour in portrait and landscape orientations.

**Steps:**
1. Enable Auto Rotate on the Android device.
2. Open Khan Academy Kids.
3. Hold the device in portrait orientation.
4. Observe the application layout.
5. Rotate the device to landscape orientation.
6. Observe the application layout again.

**Expected Result:** The application should display its supported orientation correctly without layout issues or interrupted interactions.

**Actual Result:** The application worked in landscape orientation but did not function in portrait orientation. The app was usable after rotating the device to landscape.

**Status:** Pass – Landscape orientation supported; portrait not supported


