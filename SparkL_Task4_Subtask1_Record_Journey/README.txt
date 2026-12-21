SHISUI | PROJECT SPARKL
TASK 3 – SUBTASK 5: TEST THE RECORD JOURNEY

Contents
- SparkL_Task3_Subtask5_Record_Journey.html: unified student-record journey prototype..
- data/students.json: carried-forward simulated sample dataset (unchanged).
- data/educators.json: separate fictional educator-monitoring sample collection for layout testing only.

Educator monitoring addition
- A separate “Educator monitoring” tab displays five requested fields: educator attendance, language proficiency, teaching creativity, quality of documentation, and achievement of learning targets.
- Three clearly labelled fictional educator records are included. All values are illustrative UI examples, not SparkL results or real personal data.
- The educator collection is separate from the existing student data and does not alter student records.

What is connected
- One student selector and academic-year selector drive the overview, attendance, learning/assessment, and educator-observation sections.
- The same four simulated student UIDs, centre mappings, and academic-year records are retained.
- Attendance uses the dated sample entries from the Subtask 2 package.
- Learning assessments preserve Kannada, English, Mathematics and Starting / Periodic / Ending labels.
- Observation and assessment additions are stored in browser localStorage, keyed by selected student UID and academic year.

Built-in test checks
- Two distinct simulated records are checked: Student A has dated attendance; Student B has separate academic-year records with missing attendance/assessment information.
- Student A's dated attendance entries are checked: 22 sessions = 19 Present + 3 Absent.
- Monthly totals are derived from dated entries and reconcile with yearly totals.
- Subject and assessment-period labels are checked.
- Missing information is displayed as “Not entered”, not as a real result.
- The source's separate illustrative 19/22 attendance summary is not silently treated as the same reporting period as the dated entry list; the UI labels the distinction.

Important assumptions / confirmations needed
- The source sample includes an illustrative 19/22 summary and 22 dated entries (19 Present, 3 Absent). The prototype shows both transparently because the reporting-period equivalence is not confirmed.
- Official SparkL learning-level names, skill-grade rubric, attendance capture rules, and observation guidance must be confirmed with SparkL/staff.
- All sample student and centre details are fictional.
- This is a local browser prototype, not a shared database or secure multi-user service.

Run
Open the HTML file in a modern browser. No installation or server is required.
For the built-in checks, open the “Test journey” tab.

Testing status
The test checks are computed in the page from source data. A manual browser walkthrough (including saving an observation and assessment, switching students/years, and refreshing) should still be performed before claiming full live verification.
