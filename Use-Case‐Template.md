# Use Case Specifications

---

## 1. Manage Central Curriculum
**Use Case ID:** `UC-ADM-01`  
**Use Case Name:** Manage Central Curriculum  
**Primary Actor:** Admin (المدير الأكاديمي)  

**Pre-conditions:**
* Admin is securely logged in via Firebase Auth.

**Main Success Flow:**
1. Admin navigates to the Curriculum Management section to build the learning plan.
2. System prompts the Admin to select a Level and create a specific Week.
3. Admin uses the **Rich Text Editor** to write lessons, format text, and smartly insert images.
4. Admin designs and attaches the "Basic Central Assignment" for that week using the same editor.
5. Admin assigns specific `searchTags` to the material.
6. Admin clicks "Publish".
7. *(System Action)*: System saves the lesson and assignment content programmatically as `Delta JSON` (saving image URLs instead of raw files to reduce database load).

**Post-conditions:** * The curriculum is saved, logically divided by weeks, and ready to be searched and activated by Instructors.

---

## 2. Manage Groups & Roster
**Use Case ID:** `UC-INST-01`  
**Use Case Name:** Manage Groups & Roster  
**Primary Actor:** Instructor (المدرب)  

**Pre-conditions:**
* Instructor is logged in and possesses the authority to teach specific levels.

**Main Success Flow (Adding a Student):**
1. Instructor creates a new Group/Section and names it.
2. Instructor clicks "Add Student" and enters the student's basic details.
3. Instructor clicks "Save".
4. *(System Action)*: System automatically generates a sequential `userNumber` starting from 1001+.
5. *(System Action)*: System generates a secure `username` and a 4-digit `pinCode` for the student.
6. *(System Action)*: System saves the profile and embeds the student's data within the Group document.
7. System displays the generated credentials for the Instructor to hand over to the student.

**Alternative Flows:**
* **Local Search & Track:** Instructor uses the Local Search bar to instantly find a student within the group without consuming database reads, and checks their `lastActive` status to monitor commitment.

**Post-conditions:** * The student is added, officially numbered, and capable of logging in without an email.

---

## 3. Manage Visibility & Assignments
**Use Case ID:** `UC-INST-02`  
**Use Case Name:** Manage Visibility & Assignments  
**Primary Actor:** Instructor (المدرب)  

**Pre-conditions:**
* An active Group exists, and the Admin has published the Central Curriculum.

**Main Success Flow:**
1. Instructor searches the curriculum using `searchTags` to find the appropriate weekly material.
2. Instructor decides to activate an assignment and chooses between two options:
   * **Option A (Central):** Show the pre-made Central Assignment created by the Admin.
   * **Option B (Custom):** Create a Custom Task from scratch using the `Delta JSON` advanced text editor, adding specific illustrations.
3. Instructor sets a strict `deadline` (Date & Time) for the task.
4. Instructor clicks "Activate".
5. *(System Action)*: System triggers an instant Push Notification to the students in the group regarding the new task and deadline.

**Post-conditions:** * The assignment is live, and the deadline timer is officially set.

---

## 4. Perform Assignments
**Use Case ID:** `UC-STD-01`  
**Use Case Name:** Perform Assignments  
**Primary Actor:** Student (الطالب)  

**Pre-conditions:**
* Student is securely logged in using `username` and `pinCode`.
* Student received a notification about an active assignment.

**Main Success Flow:**
1. Student opens the active assignment from the dashboard before the `deadline`.
2. System renders the question text and images (interpreting the `Delta JSON`).
3. Student types their answer using a simple, locked **Plain Text** editor. (This architectural decision prevents uploading massive files, protecting the organization's database limits).
4. Student clicks "Submit".
5. *(System Action)*: System verifies the current time against the assignment `deadline`.
6. *(System Action)*: System saves the submission and records the exact timestamp.

**Exception Flows:**
* **Deadline Passed:** If the time exceeds the deadline, the System blocks the submission and displays an error message.

**Post-conditions:** * The assignment status changes to "Pending Evaluation".

---

## 5. Evaluate Submissions
**Use Case ID:** `UC-INST-03`  
**Use Case Name:** Evaluate Submissions  
**Primary Actor:** Instructor (المدرب)  

**Pre-conditions:**
* Students have submitted answers for an active assignment.

**Main Success Flow:**
1. Instructor opens the evaluation dashboard for the assignment.
2. System displays a **Split-Screen** layout (Students list on one side, answer area on the other) for rapid grading.
3. Instructor clicks on a student's name to view their Plain Text answer.
4. Instructor evaluates the solution by selecting a final status: [Correct / Incorrect / Pending].
5. Instructor writes structured and formatted feedback for the student to correct their mistakes.
6. Instructor clicks "Save & Next".
7. *(System Action)*: System saves the feedback as `Delta JSON` and instantly triggers a notification to the student that their result is ready.

**Post-conditions:** * The student can view their final grade and formatted feedback, completing the educational cycle.