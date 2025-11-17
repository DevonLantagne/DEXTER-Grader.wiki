# Writing Rubrics

Rubrics for DEXTER are designed in Microsoft Excel and maintained as `.xlsx` files. Once the Rubric is loaded into DEXTER, it cannot be changed (see developer for assistance – changing rubrics is a future feature).

Consider copying the `RubricTemplate.xlsx` file in the [examples folder](https://github.com/DevonLantagne/DEXTER-Grader/tree/main/examples) to get started!

## Spreadsheet Format

Only one sheet should exist in an Excel file – DEXTER will only read the first sheet in the file.

Rubrics require the first row of the spreadsheet to contain the following columns (with EXACT spelling and capitalization). These columns can be in any order.

Each row contains a criterion. Completely empty rows are also acceptable. A criterion row with a Problem and Problem Weight entry defines a new problem.

| **Column Name**          | **Required** | **(Data Type) Description**                                                                                                                                                                                                                                                                    |
|--------------------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Problem**              | Yes          | (string) The name of the problem.                                                                                                                                                                                                                                                              |
| **Problem Weight**       | Yes          | (numeric) The relative weighting of the problem. DEXTER will normalize your weights such that they total 1 (100%).                                                                                                                                                                             |
| **Criteria Points**      | Yes          | (numeric) The number of points to allocate to each criterion. The sum of criteria within a problem makes up the total points of the problem. The percentage of correct points is computed, then multiplied by the Problem Weight to yield the problem's total contribution to the total grade. |
| **Part**                 | No           | (string) If a criterion belongs to a group of criteria. Does not impact scoring. This is purely cosmetic to help grade faster.                                                                                                                                                                 |
| **Criteria Name**        | Yes          | (string) The primary description of the criterion. This is shown on the app and in the grade printout to students.                                                                                                                                                                             |
| **Criteria Description** | No           | (string) A more detailed description of the criterion. Consider including more detailed solutions or grading guides. The description is not available on grade printouts - only the instructor can see them when hovering their mouse over the criterion description text.                     |


## Example Rubrics

Example `.xlsx` files can be found in the [examples](https://github.com/DevonLantagne/DEXTER-Grader/tree/main/examples) folder but several examples are explained below.

### Example 1: Standard Format

Below is a typical rubric format with all columns. This rubric has two problems: “AC AC Superposition” and “Admittance”; each are weighted (1) which will be normalized to 0.5 (50% of total grade). The empty space below the Problem name indicates that the criteria to the right all belong to that problem. The first problem has many criteria which have been cosmetically organized into three parts (a, b, and c). One of the criterion in the first problem has an extra note to remind the grader of what to look for in that problem.

<p align="center">
    <picture>
        <img alt="Example Rubric - Standard" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/rubricexample1.png" width="700">
    </picture>
</p>

### Example 2: Trimmed Example (only required columns)

Here is an example without the optional Part and Criteria Description columns.

<p align="center">
    <picture>
        <img alt="Example Rubric of only required columns" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/rubricexample2.png" width="700">
    </picture>
</p>

### Example 3: Cosmetic Tables

In this example, the empty rows beneath the Problem and Problem Weight header can be merged. Empty rows are also acceptable [row 15].

<p align="center">
    <picture>
        <img alt="A rubric with merge cells" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/rubricexample3.png" width="700">
    </picture>
</p>

### Example 4: Bad Example!

Below are some ways NOT to format the rubric. In this example, there are two violations:
1. Do not put any notes or text between Problem names [cell A6 and A7], DEXTER will think those are unique problems. Consider moving notes to the Criteria Description column.
2. Do not configure multiple weights per problem [cell B5 and B12], use the Criteria Points column to handle within-problem weighting (or consider breaking the problem into three separate problems).

<p align="center">
    <picture>
        <img alt="Bad rubric formatting" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/rubricexample4.png" width="700">
    </picture>
</p>