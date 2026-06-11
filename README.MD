# Bootcamp 2026 — Project Setup & Submission Guide

Welcome to the 2026 Bootcamp! This guide walks you through creating your project repository, developing your solution, reviewing your code with AI tools, and submitting your work for evaluation.

---

## Prerequisites

Before you begin, make sure you have:

* A GitHub account
* Git installed on your machine
* Access to the project requirements shared by the bootcamp team
* A code editor (VS Code, Cursor, Windsurf, etc.)
* An AI code review tool such as Kodezi, CodeRabbit, or any equivalent solution

---

## Step 1: Create Your Project Repository

Create a new repository in your personal GitHub account.

### Repository Naming Convention

Use the following format:

```text
bootcamp-2026-<project-name>
```

Example:

```text
bootcamp-2026-invoice-clearing
bootcamp-2026-ai-support-agent
bootcamp-2026-task-manager
```

### Repository Settings

When creating the repository:

* Set the repository visibility to **Private**
* Initialize with a README if desired

---

## Step 2: Add Bootcamp Reviewers as Collaborators

To allow project evaluation, add the assigned reviewers as collaborators to your repository.

1. Open your repository on GitHub.
2. Go to **Settings → Collaborators and Teams**.
3. Click **Add People**.
4. Add the reviewers assigned to your cohort (shared separately by the bootcamp team).
5. Ensure they have access before requesting a review.

> Your submission cannot be reviewed unless the assigned reviewers have access to your repository.

---

## Step 3: Clone Your Repository Locally

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

Example:

```bash
git clone https://github.com/sara-khan/bootcamp-2026-invoice-clearing.git
cd bootcamp-2026-invoice-clearing
```

---

## Step 4: Create a Development Branch

Do not work directly on the `main` branch.

Create a feature branch:

```bash
git checkout -b <your-name>/<project-name>
```

Example:

```bash
git checkout -b sara-khan/invoice-clearing
```

---

## Step 5: Build Your Project

Implement the requirements provided for your assigned project.

At a minimum, your repository should contain:

```text
README.md
src/
docs/
screenshots/
```

Your README should include:

* Project overview
* Setup instructions
* How to run the application
* Architecture or design decisions
* Assumptions made during implementation

---

## Step 6: Quality Requirements

All bootcamp submissions must follow the following engineering practices.

### Unit Testing

Your project must include automated unit tests for the core business logic.

**Requirements:**

- Write meaningful unit tests covering critical functionality.
- Include instructions in the `README.md` on how to run the tests.
- Ensure all tests pass before submitting your work.
- Aim for reasonable test coverage of the implemented features.

**Examples:**

```bash
npm test
# or
pytest
# or
go test ./...
```

---

## Step 7: Commit and Push Your Work

Commit your changes regularly.

```bash
git add .
git commit -m "Implement initial project solution"
git push origin <your-name>/<project-name>
```

---

## Step 8: Create a Pull Request

Open a Pull Request from your feature branch into your repository's `main` branch.

### Pull Request Title Format

```text
[Bootcamp 2026] <Your Name> — <Project Name>
```

Example:

```text
[Bootcamp 2026] Sara Khan — Invoice Clearing
```

### Pull Request Description

Include:

* Project summary
* Features completed
* Challenges encountered
* Known limitations
* Screenshots (if applicable)

---

## Step 9: GitHub Actions / CI

Your repository must include a GitHub Actions workflow that automatically validates your code on every Pull Request.

At a minimum, the workflow should:

- Check out the code
- Install dependencies
- Run unit tests
- Report success or failure in the Pull Request

Example workflow file location:

```text
.github/workflows/ci.yml
```

The Pull Request must show a successful GitHub Actions run before requesting a review.

---

## Step 10: Run an AI Code Review

Before requesting a human review, run an AI-powered code review using a tool such as:

* Kodezi
* CodeRabbit
* Cursor Review
* Any equivalent AI code review solution

Review the findings and address issues where appropriate.

Your Pull Request should include:

* Evidence that an AI review was performed
* A brief summary of the key issues identified and how they were addressed

This step is mandatory and helps ensure code quality before reviewer evaluation.

---

## Step 11: Request Review

Once your Pull Request is ready:

1. Verify that all changes have been pushed.
2. Confirm that assigned reviewers have repository access.
3. Share the Pull Request link through the designated bootcamp communication channel.
4. Notify your assigned reviewers.

---

## Submission Checklist

Before requesting a review, confirm the following:

* [ ] Repository is created in my GitHub account
* [ ] Assigned reviewers have been added as collaborators
* [ ] Work is committed to a feature branch
* [ ] Unit test created for core features
* [ ] GitHub Actions are setup to build and test the project
* [ ] Pull Request is created into the `main` branch
* [ ] README.md contains setup and usage instructions
* [ ] Screenshots or supporting evidence are included where applicable
* [ ] AI code review has been completed
* [ ] AI review findings have been addressed or documented
* [ ] Pull Request title follows the required format
* [ ] Reviewers have been notified

---

## Need Help?

If you encounter any issues, reach out through the bootcamp communication channel or contact your assigned reviewer for guidance.
