# CLAUDE.md

## Project Overview

This is a **GitHub Skills** learning repository called "Introduction to GitHub". It's an interactive course that teaches users GitHub fundamentals through hands-on activities.

## Repository Structure

```
.
├── README.md                    # Main course content (dynamically updated per step)
├── .github/
│   ├── steps/                   # Step-by-step instruction files
│   │   ├── 0-welcome.md
│   │   ├── 1-create-a-branch.md
│   │   ├── 2-commit-a-file.md
│   │   ├── 3-open-a-pull-request.md
│   │   ├── 4-merge-your-pull-request.md
│   │   └── X-finish.md
│   ├── workflows/               # GitHub Actions that track learner progress
│   │   ├── 0-welcome.yml
│   │   ├── 1-create-a-branch.yml
│   │   ├── 2-commit-a-file.yml
│   │   ├── 3-open-a-pull-request.yml
│   │   └── 4-merge-your-pull-request.yml
│   └── dependabot.yml
├── images/                      # Screenshots for course instructions
└── LICENSE                      # MIT License
```

## How the Course Works

1. Learners fork/use this template repository
2. GitHub Actions workflows listen for specific events (branch creation, commits, PRs, merges)
3. When learners complete an activity, the workflow updates README.md to show the next step
4. Progress is tracked in `.github/steps/-step.txt`

## Course Steps

1. **Create a branch** - Learn about branches by creating `my-first-branch`
2. **Commit a file** - Add a file to the new branch
3. **Open a pull request** - Create a PR to propose changes
4. **Merge your pull request** - Complete the workflow by merging

## Development Notes

- The `skills/action-update-step@v2` action handles step progression
- Workflows require specific branch names (e.g., `my-first-branch`) to trigger
- README.md content is dynamically swapped based on current step
