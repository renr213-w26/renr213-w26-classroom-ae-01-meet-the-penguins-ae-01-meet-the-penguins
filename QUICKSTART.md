# Quick Start Guide for Instructors

## Setting Up This Template in GitHub Classroom

### Step 1: Make This a Template Repository

1. Go to this repository's **Settings**
2. Scroll down to the **Template repository** section
3. Check the box ✅ **Template repository**
4. Save

### Step 2: Create a GitHub Classroom Assignment

1. Go to [GitHub Classroom](https://classroom.github.com/)
2. Select your classroom (or create one if needed)
3. Click **New assignment**
4. Choose **Individual assignment**
5. Configure the assignment:
   - **Assignment title**: `AE 01: Meet the Penguins`
   - **Repository prefix**: `ae-01-meet-the-penguins`
   - **Repository visibility**: **Private** (recommended)
   - **Template repository**: Select this repository
   - **Grant students admin access**: ✅ Yes
   - **Enable feedback pull requests**: ✅ Yes (recommended)
   - **Deadline**: Set your preferred due date
6. Click **Create assignment**

### Step 3: Share the Assignment Link

1. Copy the invitation link provided by GitHub Classroom
2. Share it with your students via:
   - Learning Management System (Canvas, Blackboard, etc.)
   - Course website
   - Email
   - Announcement

### Step 4: Monitor Student Progress

- Use the GitHub Classroom dashboard to see:
  - Who has accepted the assignment
  - Recent commits and activity
  - Submission status
- Access individual repositories to provide feedback

## What Students Will Get

When students accept the assignment, they'll receive:
- A private repository with all template files
- `README.md` with clear instructions
- `penguins.qmd` and `penguins.Rmd` files to complete
- Proper `.gitignore` configuration
- `CONTRIBUTING.md` with workflow guidance

## Files in This Template

| File | Purpose | Audience |
|------|---------|----------|
| `README.md` | Assignment overview and instructions | Students |
| `penguins.qmd` | Quarto exercise template | Students |
| `penguins.Rmd` | R Markdown exercise template | Students |
| `penguins-solutions.qmd` | Complete solutions | Instructors only |
| `CONTRIBUTING.md` | Git workflow guide | Students |
| `INSTRUCTOR.md` | Detailed teaching guide | Instructors only |
| `.gitignore` | Prevents committing temporary files | Everyone |
| `.github/classroom-config.md` | GitHub Classroom notes | Instructors only |

## Important Notes

⚠️ **Before Using as Student Template**: 

This repository includes instructor-only files that should NOT be visible to students:
- `INSTRUCTOR.md` - Teaching guide
- `QUICKSTART.md` - Setup instructions for instructors  
- `penguins-solutions.qmd` - Complete solutions

**Option 1 (Recommended)**: Keep two separate repositories:
1. Keep this repository private as your instructor version with all files
2. Create a separate repository for the student template without solution files

**Option 2**: Before making this a template, either:
- Delete the instructor-only files, OR
- Uncomment the lines in `.gitignore` to exclude them

**Option 3**: Manually delete these files from each student repository after creation (not recommended)

## Prerequisites for Students

Students need:
- R (version 4.0+)
- RStudio (recommended)
- Git installed and configured
- GitHub account

Required R packages:
```r
install.packages("tidyverse")
install.packages("palmerpenguins")
```

## Grading

See `INSTRUCTOR.md` for:
- Suggested grading rubric
- Common student issues
- Teaching tips

## Need Help?

- [GitHub Classroom Documentation](https://docs.github.com/en/education/manage-coursework-with-github-classroom)
- [GitHub Education Community](https://github.community/c/education)

---

**Ready to go?** Follow the steps above to deploy this assignment! 🐧
