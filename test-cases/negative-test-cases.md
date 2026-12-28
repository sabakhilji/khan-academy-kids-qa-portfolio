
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
