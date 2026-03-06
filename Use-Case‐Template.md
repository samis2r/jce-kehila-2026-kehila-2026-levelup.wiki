Template 1: Manage Class Roster
•	Use Case ID: UC-INST-01
•	Use Case Name: Manage Class Roster
•	Primary Actor: Instructor
•	Pre-conditions:
1.	Instructor is logged in successfully.
2.	The Organization Admin has already created the Group/Section and assigned the Instructor to it.
•	Main Success Flow (Adding a Student):
1.	Instructor selects a specific Group and clicks "Add Student".
2.	System displays a form to enter the "Student Name".
3.	Instructor enters the name and clicks "Save".
4.	(System Action): System saves the student in the database.
5.	(System Action): System automatically generates a unique Username and a random 4-Digit PIN.
6.	System displays the new credentials (Username + PIN) for the Instructor to give to the student.
•	Alternative Flows:
o	Edit Student: Instructor clicks "Edit" next to a student's name to change their display name (e.g., to resolve duplicate names).
o	Delete Student: Instructor clicks "Remove" to delete a student from the roster.
•	Post-conditions: The Class Roster is updated, and the student's account is active.
________________________________________
Template 2: Reset Student PIN
•	Use Case ID: UC-INST-02
•	Use Case Name: Reset Student PIN
•	Primary Actor: Instructor
•	Pre-conditions:
o	The student already exists in the Instructor's Class Roster.
•	Main Success Flow:
1.	Instructor searches for the student in the Class Roster.
2.	Instructor clicks the "Generate New PIN" button next to the student's name.
3.	System asks for confirmation ("Are you sure you want to reset the PIN?").
4.	Instructor clicks "Confirm".
5.	(System Action): System generates a completely new, random 4-digit PIN and replaces the old one in the database.
6.	System displays the New PIN on the screen.
•	Post-conditions:
o	The old PIN is completely disabled.
o	The student can immediately log in using the newly generated PIN.
________________________________________
Template 3: Manage Simplified Assignments
•	Use Case ID: UC-INST-03
•	Use Case Name: Manage Simplified Assignments
•	Primary Actor: Instructor
•	Pre-conditions:
o	An active Course and Group exist.
•	Main Success Flow (Creating an Assignment):
1.	Instructor clicks "Create Assignment".
2.	Instructor selects the Question Type (Text Input OR Checkbox).
3.	Instructor enters the Question text and sets the Due Date & Time.
4.	Instructor clicks "Publish".
5.	(System Action): System saves the assignment and triggers a notification for the students.
•	Alternative Flows:
o	Edit Assignment: Instructor selects an existing assignment, modifies the text or deadline, and clicks "Update".
o	Delete Assignment: Instructor clicks "Delete" to remove the assignment completely.
o	Empty Field Error: If the Instructor leaves the question empty, the System blocks publishing and shows an error.
•	Post-conditions: The assignment list is updated and visible to the target students.
________________________________________
Template 4: Perform Assignments
•	Use Case ID: UC-STD-01
•	Use Case Name: Perform Assignments
•	Primary Actor: Student
•	Pre-conditions:
o	Student is logged in using their PIN.
o	The assignment is currently active (Deadline has not passed).
•	Main Success Flow:
1.	Student clicks on the Assignment from their dashboard.
2.	System displays the Question text.
3.	Student enters the answer (by typing text or selecting a checkbox).
4.	Student clicks the "Submit" button.
5.	(System Action): System checks the current time against the assignment deadline.
6.	(System Action): System saves the student's answer in the database.
7.	System displays a "Success" message.
•	Exception Flows:
o	Deadline Passed: If the Student clicks "Submit" but the deadline just passed, the System rejects the answer and displays: "Submission Deadline Passed."
•	Post-conditions: The answer is saved, and the assignment status changes to "Submitted".
________________________________________
Template 5: Evaluate Submissions
•	Use Case ID: UC-INST-04
•	Use Case Name: Evaluate Submissions
•	Primary Actor: Instructor
•	Pre-conditions:
o	Students have submitted answers for an assignment.
•	Main Success Flow:
1.	Instructor opens the grading page for a specific assignment.
2.	System displays a split-screen layout (List of students on the side, answer area in the middle).
3.	Instructor clicks on a student's name.
4.	System displays the student's submitted answer.
5.	Instructor clicks either [Correct] or [Incorrect].
6.	(Optional) Instructor types a short feedback note.
7.	Instructor clicks "Save & Next".
8.	(System Action): System saves the grade and automatically shows the next student's answer.
•	Post-conditions: The graded student can now see their result and feedback on their dashboard.

