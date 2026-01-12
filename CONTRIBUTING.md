# Contributing Guidelines

## For Students

### Getting Started

1. **Accept the Assignment**: Click on the GitHub Classroom assignment link provided by your instructor
2. **Clone Your Repository**: Clone your personal copy of the assignment repository to your computer
3. **Work on the Assignment**: Complete the exercises in the `penguins.qmd` or `penguins.Rmd` file
4. **Commit Regularly**: Make commits as you complete each exercise
5. **Push Your Work**: Push your commits to GitHub before the deadline

### Workflow

```bash
# Clone your repository
git clone https://github.com/[organization]/[your-repo-name].git
cd [your-repo-name]

# Work on the assignment in RStudio or your preferred editor

# Check what files have changed
git status

# Add your changes
git add penguins.qmd  # or penguins.Rmd

# Commit with a descriptive message
git commit -m "Complete Exercise 1 and 2"

# Push to GitHub
git push origin main
```

### Best Practices

- **Commit Often**: Make small, frequent commits with clear messages
- **Test Your Code**: Make sure your R Markdown/Quarto document renders before submitting
- **Ask for Help**: If you're stuck, ask questions in the course forum or office hours
- **Check GitHub**: Verify your changes appear on GitHub after pushing

### Common Issues

**Problem**: "Error in library(tidyverse)"
- **Solution**: Install the package first with `install.packages("tidyverse")`

**Problem**: "Fatal: Authentication failed"
- **Solution**: Set up Git credentials or use a personal access token

**Problem**: Document won't render
- **Solution**: Check for errors in your code chunks and make sure all packages are installed

## For Instructors

### Setting Up the Template

1. Enable this repository as a template in Settings
2. Create a GitHub Classroom assignment using this template
3. Configure assignment settings (deadline, feedback, etc.)
4. Share the assignment link with students

### Providing Feedback

- Use the feedback pull request feature in GitHub Classroom
- Add inline comments on student code
- Use the Issues tab for general feedback
- Reference the `penguins-solutions.qmd` file for correct answers
