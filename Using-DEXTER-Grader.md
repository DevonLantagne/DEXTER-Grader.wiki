This page shows you how to use DEXTER Grader's UI to grade student submissions.

<p align="center">
    <picture>
        <img alt="Example Rubric - Standard" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/dexter_ui.png" width="700">
    </picture>
</p>

# Navigation

Imagine a 2D matrix where students are the rows and problems are the columns. DEXTER allows you to navigate in either direction. This allows you to grade the same problem across all students before advancing to the next problem, OR you can grade all problems for a student.

## Students

You can select a student to grade by selecting the dropdown in the `Student Summary` section. 

You can also use your `UP` and `DOWN` arrow keys on your keyboard to change students.

## Problems

You can select different problems by using the dropdown in the `Problem` section.

You can also use your `LEFT` and `RIGHT` arrow keys on your keyboard to change problems.

# Assessing Using the Rubric

For each criteria item in the `Problem` section, you can assign partial credit or give full credit by clicking the button next to each criteria item.

There are also two buttons at the top of the `Problem` section: `Full Credit` and `No Credit` to quickly assign full or no credit to all criteria items listed for this problem.

For each criteria item there is also a button to enter custom feedback: `FdBk`. Clicking this button will open a text UI to enter custom feedback that will be visible on the student's report. DEXTER logs all feedback across all problems and students within a project which allows you to reuse previous comments. Students with feedback for an item will have `FdBk` in bold text.

# Exporting Graded Rubrics for Students

After all students and problems have been assessed, you can use DEXTER to generate grade reports to distribute to students. In the menu bar, select `Export > All Students (PDF)...` which will prompt you to select a folder to store a PDF for each student. The report will show each problem's total score, its weight compared to other problems, and each criteria item. Criteria items will also include any optional feedback via the `FdBk` button.
