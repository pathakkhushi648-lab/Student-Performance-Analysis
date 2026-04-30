Student Performance & Behavior Analysis Dashboard

Project Overview
This Power BI dashboard project analyzes student academic performance using multiple related datasets including student information, attendance records, behavior tracking, and exam scores. The dashboard provides interactive insights that help identify academic trends, attendance patterns, and the relationship between behavior and performance.


Objectives

* Analyze student academic performance
* Track attendance patterns
* Monitor student behavior records
* Compare subject-wise and class-wise performance
* Identify performance trends across terms
* Create an interactive dashboard for better decision-making

Dataset Used
The project uses four related datasets:

 1. Students Table

Contains:

* StudentID
* Name
* Gender
* Class
* Section

 2. Scores Table

Contains:

* StudentID
* Subject
* ExamType
* Score
* MaxScore
* Term

 3. Attendance Table

Contains:

* StudentID
* Date
* Status
* Reason

4. Behavior Table

Contains:

* StudentID
* Date
* BehaviorType
* Notes


Data Model
The dashboard follows a relational data model:

* Students → Scores
* Students → Attendance
* Students → Behavior

Relationship Type:

One-to-Many (1:*)

This structure enables interactive filtering and accurate analysis across all visuals.



KPIs Used

* Total Students
* Average Score
* Percentage Score
* Attendance Percentage
* Highest Score
* Lowest Score
* Pass Percentage
* Behavior Count


Dashboard Visuals

Overview Dashboard

* KPI Cards
* Bar Chart: Average Score by Subject and Class
* Donut Chart: Gender Distribution
* Line Chart: Performance Trend by Term
* Slicers for filtering

Performance Analysis

* Subject-wise performance comparison
* Top student analysis
* Detailed score tables

Attendance & Behavior Analysis

* Attendance Percentage tracking
* Behavior type distribution
* Scatter Plot: Attendance vs Performance

Advanced Features

* Interactive Slicers
* Drill-through pages
* Dynamic filtering
* KPI Cards
* Scatter Plot Analysis


Key Insights

* Students with better attendance generally perform better academically.
* Subject-wise analysis helps identify strengths and weak areas.
* Behavior records provide additional insights into student performance patterns.
* Interactive visuals improve data exploration and analysis.

Tools & Technologies

* Power BI
* DAX (Data Analysis Expressions)
* Power Query
* Data Modeling

DAX Measures Used

Average Score =
AVERAGE('Scores - Scores'[Score])


Percentage =
DIVIDE(
    SUM('Scores - Scores'[Score]),
    SUM('Scores - Scores'[MaxScore])
) * 100

Attendance Percentage =
DIVIDE([Present Days], [Total Days]) * 100

Pass Percentage =
DIVIDE([Pass Count], COUNT('Scores - Scores'[Score])) * 100


Conclusion
This project demonstrates how Power BI can transform raw educational data into meaningful insights using data visualization, DAX calculations, and interactive reporting techniques. The dashboard helps improve academic monitoring and supports better educational decision-making.


Author
Swarna Ajay Pathak
