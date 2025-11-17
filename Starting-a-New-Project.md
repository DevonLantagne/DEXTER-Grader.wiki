This guide shows how to prepare materials for a DEXTER project.

# Preparing Class Lists for DEXTER

The first step is to source a class list of student names. There are two methods to creating a class list: Import from Canvas or Import from myMSOE.

> [!CAUTION]
> Importing from myMSOE will be removed in a future release!

## Importing from Canvas LMS

1. Navigate to your Canvas course’s **Home page**.

2. On the rightmost side of the window, click the **New Analytics** button. 

<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/importCanvas1.png">
        <source media="(prefers-color-scheme: light)" srcset="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/importCanvas1.png">
        <img alt="Select New Analytics" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/importCanvas1.png" width="250">
    </picture>
</p>

3. In **New Analytics**, click on the **Reports** tab. Then click **Run Report** for the Class Roster.

<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/importCanvas2.png">
        <source media="(prefers-color-scheme: light)" srcset="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/importCanvas2.png">
        <img alt="Obtaining a class roster" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/importCanvas2.png" width="650">
    </picture>
</p>

4. A `.csv` file should be downloaded. The default name is likely not ideal; consider renaming the `.csv` file to your course or section. You can store this anywhere on your computer but remember where you put it.

# Preparing a Rubric

See the [Writing Rubrics](https://github.com/DevonLantagne/DEXTER-Grader/wiki/Writing-Rubrics) section to create a rubric in Microsoft Excel. Save this file somewhere on your computer.

<p align="center">
    <picture>
        <img alt="Example Rubric - Standard" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/rubricexample1.png" width="700">
    </picture>
</p>

# Creating a DEXTER Project

With the `classlist.csv` and `rubric.xlsx` file (or whatever you named them), we can now create a DEXTER project (a `.dex` file) which will combine these two files and save grades.

1. Launch DEXTER.

2. In the top menu select `File > New Project...`

3. A new dialog window will pop up asking for the two setup files. Clicking `Browse...` will open a file picker UI to select the files you created earlier. DEXTER will show the name of the file as confirmation that it was read successfully. If there are formatting issues, DEXTER will not accept the files.

    If your class list contains multiple sections, you can select specific sections to include in this project or select all sections to include all sections. All selected sections will use the same rubric - so if you wrote two different assignments/rubrics per section, you will want two separate DEXTER projects.

    When both files are loaded and section selected, click `Create New Project`.

<p align="center">
    <picture>
        <img alt="Example Rubric - Standard" src="https://github.com/DevonLantagne/DEXTER-Grader/blob/main/docs/images/new_project_dialog.png" width="600">
    </picture>
</p>

4. DEXTER will now ask where you want to save the `.dex` project file. Once this file is created, the class list and rubric are no longer associated with the DEXTER project. The `.dex` file contains the class list and rubric within itself.

> [!WARNING]
> DEXTER cannot change a rubric once it is imported! This will be addressed in a future release. If something really needs to be changed, please contact Devon (the developer) to perform brain surgery on your `.dex` file.

You will now see your rubric rendered in DEXTER for a student. You can now start interacting with DEXTER to assist your grading. See the Usage guide on using DEXTER.