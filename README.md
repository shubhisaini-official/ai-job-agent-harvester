# AI Job Agent — Sprint 1: Zero to Coder (Cline + VS Code)

## Overview
This repository tracks the development of my AI Job Agent built during the AI Job Agent Cohort. Sprint 1, Day 1 focuses on commanding AI agents using the agentic loop in VS Code via **Cline**, creating automated data scripts without writing code manually.

---

## Workflow & Prompts Executed

### Prompt 1: Initial Script Generation (Plan ➔ Act)
    "Create a Python script called hello_jobs.py that prints a list of 5 fake job titles and the company that posted them, formatted as a table. Then run the script and show me the output."

### Prompt 2: Iterative Refinement & Data Export
    "Now save those jobs to a CSV file called jobs.csv instead of printing them."

---

## The Agentic Loop Model

    +-----------------+      +-----------------+      +--------------------+
    | 1. User Prompt  | ---> | 2. Cline Plan   | ---> | 3. Propose Action  |
    +-----------------+      +-----------------+      +--------------------+
                                                                |
                                                                v
    +-----------------+      +-----------------+      +--------------------+
    | 5. Next Iter.   | <--- | Read Output     | <--- | 4. User Approval   |
    +-----------------+      +-----------------+      +--------------------+

---

## Core Learnings & Guardrails
* **Plan Mode vs. Act Mode:** Always draft the architectural steps in Plan mode before granting file edit/execution permissions in Act mode.
* **Human-in-the-Loop Review:** Approving diffs line-by-line prevents unvetted terminal execution and code hallucinations.
* **Iterative Prompting:** Complex workflows are built conversationally in small, verifiable steps.

---

## Execution Proof

### 1. Cline Diff & Code Generation
![Cline Diff](docs/01-cline-plan-diff.png)

### 2. Terminal Output & CSV Export
![Terminal Execution](docs/02-terminal-execution.png)
![CSV Output](docs/03-csv-output.png)
