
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

**Actual Result:** The green tick remained visible in the Library, but reopening the activity started the letter-tracing exercise from the beginning.

**Status:** Pass – Observed behaviour documented.

