# Instructor Guide

## Overview

This repository serves as a template for GitHub Classroom assignments focusing on introductory data analysis with R using the Palmer Penguins dataset.

## Learning Objectives

Students will:
- Load and explore datasets in R
- Create visualizations using ggplot2
- Perform basic data manipulation with dplyr
- Practice reproducible research with R Markdown/Quarto
- Gain experience with version control using Git and GitHub

## Assignment Structure

### Files Included

- **README.md**: Student-facing instructions and overview
- **penguins.qmd**: Quarto document with exercises (preferred)
- **penguins.Rmd**: R Markdown version for compatibility
- **penguins-solutions.qmd**: Complete solutions for instructor reference
- **CONTRIBUTING.md**: Detailed workflow guide for students
- **.gitignore**: Prevents committing unnecessary files

### Exercises

1. **Data Exploration** (Exercises 1-2): Basic functions like `glimpse()` and `summary()`
2. **Visualization** (Exercises 3-5): Bar plots, scatter plots, and aesthetic mappings
3. **Data Manipulation** (Exercises 6-7): Filtering and grouping operations
4. **Bonus Challenge**: Advanced visualization with boxplots

## Setting Up in GitHub Classroom

### 1. Enable Template Repository

1. Go to repository Settings
2. Check "Template repository" under "Template repository"
3. Save changes

### 2. Create Assignment in GitHub Classroom

1. Navigate to your GitHub Classroom
2. Click "New Assignment"
3. Choose "Individual assignment"
4. Set assignment title: "AE 01: Meet the Penguins"
5. Select this repository as the template
6. Configure settings:
   - **Deadline**: Set appropriate due date
   - **Repository visibility**: Private (recommended)
   - **Grant students admin access**: Yes
   - **Enable feedback pull requests**: Yes (recommended)

### 3. Optional: Set Up Autograding

If you want automated testing, create `.github/classroom/autograding.json` with test configurations. Example tests might check:
- Whether the document renders without errors
- Presence of specific function calls
- Correct output values

## Teaching Tips

### Before the Assignment

- Ensure students have R and RStudio installed
- Have students install required packages in advance
- Demonstrate basic Git workflow (clone, commit, push)
- Show how to render Quarto/R Markdown documents

### During the Assignment

- Monitor student repositories for common issues
- Use GitHub Classroom dashboard to track progress
- Provide feedback via pull requests or Issues
- Hold office hours for troubleshooting

### After the Assignment

- Review `penguins-solutions.qmd` for grading reference
- Use feedback pull requests for detailed comments
- Discuss common mistakes or interesting approaches in class
- Share exemplary student work (with permission)

## Grading Rubric (Suggested)

| Component | Points | Criteria |
|-----------|--------|----------|
| Code Completeness | 40 | All exercises attempted with reasonable effort |
| Code Correctness | 30 | Solutions produce expected output |
| Code Quality | 15 | Code is readable, properly formatted, and follows R conventions |
| Interpretation | 10 | Written answers demonstrate understanding |
| Reproducibility | 5 | Document renders without errors |
| **Total** | **100** | |

## Common Student Issues

### Technical Issues

1. **Package Installation Errors**
   - Solution: Direct students to install packages from CRAN
   - Common problem: Missing system dependencies on Linux

2. **Git Authentication**
   - Solution: Guide students to set up SSH keys or personal access tokens
   - Provide documentation links

3. **Rendering Errors**
   - Solution: Check for unmatched code chunk delimiters
   - Ensure all packages are loaded

### Conceptual Issues

1. **ggplot2 Syntax**
   - Common confusion: When to use `+` vs `|>` (pipe)
   - Remind students about aesthetic mappings with `aes()`

2. **dplyr Functions**
   - Common mistake: Forgetting to assign results with `<-`
   - Confusion between `filter()` (rows) and `select()` (columns)

## Customization

Feel free to modify this template:
- Add or remove exercises based on course level
- Include additional datasets or examples
- Adjust difficulty of bonus challenges
- Add specific style requirements (e.g., follow tidyverse style guide)

## Resources for Students

Recommended supplementary materials:
- [R for Data Science (2e)](https://r4ds.hadley.nz/)
- [RStudio Education](https://education.rstudio.com/)
- [Palmer Penguins Package](https://allisonhorst.github.io/palmerpenguins/)
- [ggplot2 Cheat Sheet](https://github.com/rstudio/cheatsheets/blob/main/data-visualization.pdf)

## Questions or Issues?

If you encounter problems with this template or have suggestions for improvements, please open an issue in the repository or contact the course instructor.
