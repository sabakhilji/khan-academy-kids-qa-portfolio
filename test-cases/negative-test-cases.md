
# Negative and Edge-Case Test Cases – Khan Academy Kids

**Platform:** Android  
**Device:** Samsung Galaxy S25  
**Test Type:** Manual Negative Testing

---

## Test Case 1: Exit Activity Before Completion

**Test Case ID:** TC-NEG-001

**Objective:** Verify application behaviour when the learner exits an activity before completing it.

**Preconditions:** The application is open and the English letter-drawing activity is available.

**Steps:**
1. Open the letter-drawing activity.
2. Start tracing a letter.
3. Stop before completing the activity.
4. Navigate back to the Library.
5. Observe the application behaviour.

**Expected Result:** The application should return to the Library without crashing or freezing. The incomplete activity should not incorrectly appear as completed.

**Actual Result:** When the learner exited the letter-tracing activity before completion and closed the application, reopening the activity started the exercise from the beginning.

**Status:** Pass – Activity restarted successfully.


---

## Test Case 2: Reopen a Completed Activity

**Test Case ID:** TC-NEG-002

**Objective:** Verify application behaviour when reopening an already completed letter-tracing activity.

**Steps:**
1. Complete a letter-tracing activity.
2. Confirm that the green tick appears in the Library.
3. Close the application.
4. Reopen Khan Academy Kids.
5. Navigate to the same activity.
6. Observe whether the activity resumes or starts again.

**Expected Result:** The application should reopen the activity without errors and handle the previous completion status consistently.

**Actual Result:** The completed activity reopened from the beginning. The learner could repeat the exercise. After exiting without completing it again, the green tick remained visible in the Library.

**Status:** Pass – Observed behaviour documented.


---

## Test Case 3: Verify Audio When Device Is Muted

**Test Case ID:** TC-NEG-003

**Objective:** Verify application behaviour when device media volume is muted.

**Steps:**
1. Open the letter-tracing activity.
2. Set device media volume to zero.
3. Tap the audio or pronunciation control.
4. Observe the application.
5. Increase media volume.
6. Test audio playback again.

**Expected Result:** The application should continue functioning normally when muted and play audio when media volume is restored.

**Actual Result:** When the device media volume was set to zero, the activity continued working, but no warning or visual indication appeared. After restoring the media volume, audio playback worked normally again.

**Status:** Pass

## Test Case 4: Verify Activity Behaviour After App Interruption

**Test Case ID:** TC-NEG-004

**Objective:** Verify that the activity behaves correctly when interrupted by navigating to another app.

**Steps:**
1. Open the letter-tracing activity.
2. Start tracing a letter.
3. Press the Home button or swipe up to leave the app.
4. Open another application briefly.
5. Return to Khan Academy Kids.
6. Observe the activity.

**Expected Result:** The application should return without crashing and handle the interrupted activity consistently.

**Actual Result:** After returning to Khan Academy Kids, the letter-tracing activity reopened normally from the beginning. The app did not return to the Library. After completing the activity again, the app navigated back to the Library.

**Status:** Pass

## Test Case 5: Verify Activity Behaviour During an Incoming Phone Call

**Test Case ID:** TC-NEG-005

**Objective:** Verify that the activity handles an incoming phone call without crashing or losing its state unexpectedly.

**Precondition:** The device has an active SIM or calling service.

**Steps:**
1. Open Khan Academy Kids.
2. Start a letter-tracing activity.
3. Begin tracing a letter without completing it.
4. Receive an incoming phone call.
5. Answer or dismiss the call.
6. Return to Khan Academy Kids.
7. Observe the activity.

**Expected Result:** The app should return without crashing and handle the interrupted activity consistently.

**Actual Result:** Not tested.

**Status:** Not Run

## Test Case 6: Verify Activity Behaviour When Internet Is Disconnected

**Test Case ID:** TC-NEG-006

**Objective:** Verify how the letter-tracing activity behaves when the internet connection is lost.

**Steps:**
1. Open Khan Academy Kids.
2. Start a letter-tracing activity.
3. Turn off Wi-Fi and mobile data.
4. Continue the activity.
5. Observe whether the activity continues working.
6. Try navigating back to the Library.
7. Observe any error messages or loading indicators.

**Expected Result:** The app should handle the loss of internet connectivity gracefully without crashing.

**Actual Result:** After Wi-Fi and mobile data were turned off, the app played a verbal message explaining that the internet connection was unavailable. It suggested asking a grown-up for help or navigating to the Library. The Library remained accessible in offline mode, and the word "Offline" was highlighted on the Library page.

**Status:** Pass

## Test Case 7: Verify App Behaviour After Internet Connection Is Restored

**Test Case ID:** TC-NEG-007

**Objective:** Verify that the app handles restored internet connectivity correctly after being used offline.

**Steps:**
1. Open Khan Academy Kids.
2. Turn off Wi-Fi and mobile data.
3. Navigate to the Library.
4. Confirm that the Offline indicator is displayed.
5. Turn Wi-Fi or mobile data back on.
6. Return to the Library.
7. Observe whether the Offline indicator disappears and online functionality is restored.

**Expected Result:** The app should recognize the restored internet connection and return to online mode without crashing.

**Actual Result:** After Wi-Fi or mobile data was restored, the Offline indicator disappeared from the Library page, indicating that the app had recognized the restored internet connection.

**Status:** Pass

## Test Case 8: Verify Rapid Navigation Between Screens

**Test Case ID:** TC-NEG-008

**Objective:** Verify that the app handles repeated navigation between the Library and activity screens.

**Steps:**
1. Open Khan Academy Kids.
2. Navigate to the Library.
3. Open a letter-tracing activity.
4. Return to the Library before completing the activity.
5. Repeat these steps several times.
6. Observe the app's behaviour.

**Expected Result:** The app should navigate between screens smoothly without crashing, freezing, or displaying incorrect screen content.

**Actual Result:** The app navigated between the Library and letter-tracing activity normally during all five attempts. No freezing, crashes, delays, or unexpected screen behaviour were observed.

**Status:** Pass

## Test Case 9: Verify Behaviour When an Activity Is Tapped Repeatedly

**Test Case ID:** TC-NEG-009

**Objective:** Verify that repeated rapid taps on an activity do not cause unexpected navigation or duplicate activity screens.

**Steps:**
1. Open Khan Academy Kids.
2. Navigate to the Library.
3. Select a letter-tracing activity.
4. Quickly tap the activity several times while it is opening.
5. Observe the app's behaviour.

**Expected Result:** The app should open the activity normally without creating duplicate screens, freezing, or crashing.

**Actual Result:** After tapping the letter-tracing activity several times quickly, the app opened the activity normally once. No duplicate screens, freezing, or unexpected behaviour were observed.

**Status:** Pass

## Test Case 10: Verify Activity Behaviour When Device Screen Is Locked

**Test Case ID:** TC-NEG-010

**Objective:** Verify that the app handles screen locking and unlocking during an active learning activity.

**Steps:**
1. Open Khan Academy Kids.
2. Start a letter-tracing activity.
3. Begin tracing a letter without completing it.
4. Press the device power button to lock the screen.
5. Wait approximately 10 seconds.
6. Unlock the device.
7. Return to Khan Academy Kids.
8. Observe the activity.

**Expected Result:** The app should return without crashing and handle the interrupted activity consistently.

**Actual Result:** After locking and unlocking the device, Khan Academy Kids continued working normally. No crashes, freezing, or unexpected behaviour were observed.

**Status:** Pass

## Test Case 11: Verify Android Back Navigation During an Activity

**Test Case ID:** TC-NEG-011

**Objective:** Verify that the app handles the Android Back gesture while a learning activity is in progress.

**Steps:**
1. Open Khan Academy Kids.
2. Navigate to the Library.
3. Open a letter-tracing activity.
4. Start tracing a letter without completing it.
5. Use the Android Back gesture or Back button.
6. Observe the app's behaviour.

**Expected Result:** The app should handle the Back action without crashing or freezing and navigate appropriately.

**Actual Result:** Pressing the Android Back button caused Khan Academy Kids to exit immediately and return to the device home screen. No confirmation message appeared. This behaviour occurred on the Home page, Library page, and letter-tracing activity.

**Status:** Observed – Expected behaviour requires further investigation.



**Status:** Observed – Expected behaviour requires further investigation.

