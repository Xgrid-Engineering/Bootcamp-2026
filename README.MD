# Bootcamp 2026 — Setup Guide

Welcome to the 2026 Bootcamp! This guide walks you through forking the repository, completing your project, and submitting your work via a Pull Request.

---

## Prerequisites

Before you begin, make sure you have:

- A **GitHub account**
- **Git** installed on your machine
- Access to the bootcamp repository (link shared by your program coordinator)

---

## Step 1: Fork the Repository

1. Open the bootcamp repository: [github.com/Xgrid-Engineering/Bootcamp-2026](https://github.com/Xgrid-Engineering/Bootcamp-2026)
2. Click the **Fork** button in the top-right corner of the page.
3. Select your personal GitHub account as the fork destination.
4. Wait for GitHub to create your fork — you will be redirected to your copy of the repo.

---

## Step 2: Clone Your Fork Locally

```bash
git clone https://github.com/<your-username>/Bootcamp-2026.git
cd Bootcamp-2026
```

---

## Step 3: Set Up the Upstream Remote

This keeps your fork in sync with the original bootcamp repository.

```bash
git remote add upstream https://github.com/Xgrid-Engineering/Bootcamp-2026.git
git remote -v   # verify both origin and upstream are listed
```

---

## Step 4: Create a Branch for Your Work

Never commit directly to `main`. Create a dedicated branch named after yourself and your project.

```bash
git checkout -b <your-name>/<project-name>
# Example: git checkout -b sara-khan/invoice-clearing
```

---

## Step 5: Complete Your Project

Work inside the folder designated for your project submission:

```
<project-folder>/submissions/<your-name>/
```

Create that folder if it does not exist. Place all your code, screenshots, and documentation here. Refer to the project-specific README for what to include.

---

## Step 6: Commit and Push Your Work

```bash
git add .
git commit -m "Add <your-name> submission for <project-name>"
git push origin <your-name>/<project-name>
```

---

## Step 7: Open a Pull Request

1. Go to your fork on GitHub (`https://github.com/<your-username>/Bootcamp-2026`).
2. Click **Compare & pull request** (GitHub will prompt this after a push).
3. Set the **base repository** to `Xgrid-Engineering/Bootcamp-2026` and **base branch** to `main`.
4. Fill in the PR title and description:
   - **Title:** `[Bootcamp 2026] <Your Name> — <Project Name>`
   - **Description:** Briefly describe what you built, what you learned, and any optional parts you completed.
5. Click **Create pull request**.

---

## Step 8: Add Reviewers

After the PR is open:

1. On the right-hand side of the PR page, click the **gear icon** next to **Reviewers**.
2. Add the reviewers assigned to your cohort (names shared by your coordinator).
3. Notify your reviewers via the bootcamp communication channel once the PR is raised.

---

## Keeping Your Fork Up to Date

If the bootcamp repo is updated during the program, sync your fork before continuing work:

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

Then rebase your working branch if needed:

```bash
git checkout <your-name>/<project-name>
git rebase main
```

---

## Submission Checklist

Before requesting a review confirm the following:

- [ ] Work is inside `<project-folder>/submissions/<your-name>/`
- [ ] A `README.md` is included describing your work and how to run it
- [ ] Screenshots are attached as proof of completion
- [ ] PR title follows the format: `[Bootcamp 2026] <Your Name> — <Project Name>`
- [ ] Reviewers have been added to the PR
- [ ] Reviewers have been notified

---

## Need Help?

Reach out in the bootcamp communication channel or tag your reviewer directly in a PR comment.
