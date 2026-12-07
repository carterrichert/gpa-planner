# GPA Planner
BTE320 Pair-Programming Project - Carter Richert & Hayden Hart

A course and GPA planner built in Python. It tracks courses and grades, calculates your current grade and projected GPA, tells you what score you need on the final, and checks prerequisite chains. It ends with a Pandas grade report.

## How to run
Open `BTE320_PairProg_GpaPlanner.ipynb` and click **Open in Colab**, then Runtime --> Run all. The last cell starts the interactive menu.

## Menu options
1. Show courses and GPA
2. Add a course
3. Add a grade
4. What do I need on the final?
5. Check prerequisites
6. Course summary table
7. Grade chart

## Class concepts used
- **OOP & encapsulation:** `Course` and `Student` classes, private `__credits` with getter/setter
- **Inheritance & polymorphism:** abstract `GradedItem` class with `Homework`, `Quiz`, `Exam`, `FinalExam`, `Project`, `Participation`, `Attendance` subclasses
- **Recursion:** `all_prereqs()` finds every prerequisite in a course's chain
- **Data structures:** dictionaries (courses, catalog, menu), sets (completed courses, departments), lists
- **Strings:** `.strip()`, `.upper()`, `.title()`, `.split()` to clean user input
- **Exceptions:** `try`/`except`, `raise ValueError`, `assert` for weights adding to 100%
- **Pandas:** `to_csv`, `read_csv`, `drop_duplicates`, `isnull().sum()`, `describe()`, `isin()` filtering, boxplot and bar chart

Built with basic Python, OOP, and Pandas only. No external APIs, web frameworks, or machine learning.
