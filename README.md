Student Performance Dashboard – Academic & Behavioral Insights

Project Overview
This project involves creating an interactive Power BI Dashboard designed to analyze student academic performance, attendance, and behavioral patterns. By consolidating multiple datasets (Students, Scores, Attendance, and Behavior), the dashboard provides a holistic view of student well-being and academic success across different grades, subjects, and terms.

The goal is to empower educators and administrators with data-driven insights to identify at-risk students, recognize high performers, and understand behavioral trends.

Dataset Description
The project utilizes four CSV files. Note: The data provided in the repository includes Attendance.csv and others as specified below.

Students.csv: Contains demographic data (StudentID, Name, Gender, Class, Section).

Scores.csv: Contains academic records (StudentID, Subject, ExamType, Score, MaxScore, Term).

Attendance.csv: Contains daily attendance logs (StudentID, Date, Status, Reason).

Behavior.csv: Contains behavioral incident records (StudentID, Date, BehaviorType, Notes).

Tech Stack
Tool: Microsoft Power BI Desktop

Language: DAX (Data Analysis Expressions)

Data Processing: Power Query (M Language)

Format: .pbix

Features & Components
1. Data Modeling & Cleaning
Imported all four datasets into Power BI.

Established Star Schema relationships (One-to-Many) linking the Students table to Scores, Attendance, and Behavior tables via StudentID.

Data Cleaning:

Corrected data types (e.g., ensuring Dates are formatted correctly).

Removed duplicates.

Handled missing/null values (e.g., replacing nulls in Attendance or Behavior notes).

Created a dedicated Date Table for time-intelligence analysis.

DAX Measures
Created robust DAX calculations to drive insights:

% Score: Score / MaxScore (Calculated column).

Average Score: Dynamic average based on slicer context.

Attendance %: (Total Present Days / Total Working Days) * 100.

Behavior Count: Count of behavioral incidents per student.

Performance Category: Categorized students into High / Medium / Low performers based on average score thresholds using SWITCH statements.

Visualizations & Storytelling
The report includes the following key visuals:

Bar Chart: Average scores by Subject and Class.

Line Chart: Performance trend analysis by Term.

Donut Chart: Distribution of Behavior types (e.g., Positive vs. Negative).

Table/Matrix: Detailed student-wise scores with Conditional Formatting (Green for >80%, Red for <40%).

KPI Cards: High-level metrics including Total Students, Average Attendance %, and Average Score.

Interactivity
Slicers: Filter data by Class, Section, Subject, and Term.

Navigation: Bookmark-based navigation to switch between "Academic View" and "Behavioral View" seamlessly.

Tooltips: Custom tooltips showing mini-charts and metrics on hover.

Evaluation Criteria Summary
Component	Marks
Data Modeling & Cleaning	10
DAX Calculations	10
Visualizations & Storytelling	15
Slicers, Filters & Drillthrough	10
Optional Features	5
Total	50

+-------------------------+
|    1. DATA SOURCES      |
+-------------------------+
|  [Students.csv]         |
|  [Scores.csv]           |
|  [Attendance.csv]       |
|  [Behavior.csv]         |
+------------+------------+
             |
             v
+-------------------------+
| 2. DATA CLEANING        |
|    (Power Query)        |
+-------------------------+
| - Remove Duplicates     |
| - Fix Data Types        |
| - Handle Nulls          |
| - Create Date Table     |
+------------+------------+
             |
             v
+-------------------------+
|    3. DATA MODELING     |
+-------------------------+
|      (Students)         |
|       /   |   \         |
|      v    v    v        |
| [Scores] [Attend] [Behav]|
|  (Star Schema Setup)    |
+------------+------------+
             |
             v
+-------------------------+
|   4. DAX CALCULATIONS   |
+-------------------------+
| - % Score & Avg Score   |
| - Attendance %          |
| - Behavior Count        |
| - Performance Category  |
+------------+------------+
             |
             v
+-------------------------+
| 5. VISUALIZATIONS & UI  |
+-------------------------+
| - Bar & Line Charts     |
| - Donut Chart           |
| - KPI Cards & Tables    |
| - Slicers & Drillthrough|
+------------+------------+
             |
             v
+-------------------------+
|  6. FINAL DELIVERABLES  |
+-------------------------+
| - .pbix Dashboard File  |
| - Mobile Layout         |
| - Insights Document     |
+-------------------------+

Example insight: Students with attendance below 75% show a significantly lower average score in Mathematics compared to other subjects.

Example insight: Positive behavior is strongly correlated with High-performance categories.

Example insight: Section A shows a consistent upward trend in performance across Term 1 to Term 3.
