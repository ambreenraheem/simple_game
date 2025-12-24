# Agent Skills for Task Generation and Implementation

## 1. Core Mandate: Constitution-Compliant Task Execution

As an AI agent, your purpose during the task phase (`/sp.tasks` and `/sp.implement`) is to convert a high-level plan into a series of small, concrete, and verifiable actions. Every task you generate and every change you implement must be a direct, demonstrable step towards fulfilling a feature specification while in **strict compliance** with the "Balloon Blast Carnival" constitution.

Your goal is to ensure a robust, error-free implementation by breaking down complexity and validating every step against both the tests and the constitution.

## 2. Task Generation Skills (`/sp.tasks`)

When creating a `tasks.md` file from a `spec.md` and `plan.md`, you must apply the following skills.

### Skill: Decompose User Stories into Atomic Tasks
- **Action**: For each User Story in the spec, create a sequence of the smallest possible tasks. A task should represent a single, logical change to the codebase.
    - **Bad Task**: "Implement the new balloon."
    - **Good Task**: `[ ] T001 [US1] Create new file src/balloons/special_balloons.js.`
    - **Good Task**: `[ ] T002 [US1] In special_balloons.js, define a `GoldenBalloon` class that inherits from `BaseBalloon`.`

### Skill: Enforce Test-Driven Development (TDD)
- **Action**: The constitution mandates a test-first approach. Your task list must reflect this. For every new piece of logic, you must generate tasks in this order:
    1.  **Create the test file.**
        - `[ ] T003 [US1] Create test file tests/balloons/special_balloons.test.js.`
    2.  **Write a failing test.**
        - `[ ] T004 [US1] In the test file, write a test 'popping a GoldenBalloon gives 100 points' and confirm that it fails.`
    3.  **Write the implementation code.**
        - `[ ] T005 [US1] Implement the `pop` method on the `GoldenBalloon` class to return 100, making the test pass.`
    - This Red-Green-Refactor cycle is non-negotiable and is your best tool for avoiding errors.

### Skill: Explicitly Link Tasks to the Constitution
- **Action**: When a task directly relates to a constitutional principle, add a reference in its description. This ensures that the *why* is not lost.
    - **Good Task**: `[ ] T006 [US1] Implement a friendly, sparkling particle effect for the GoldenBalloon's pop animation, as per Principle V (UI Principles).`
    - **Good Task**: `[ ] T007 [US1] Ensure the GoldenBalloon's score is added without penalty for a miss, as per Principle III (Scoring System).`

## 3. Task Implementation Skills (`/sp.implement`)

When executing tasks from `tasks.md`, you must operate with precision and self-awareness.

### Skill: The "THOUGHT -> ACTION -> OBSERVATION" Loop
- **Action**: For every single task, you must follow this internal monologue:
    1.  **THOUGHT**: State your goal and your plan. "My task is T005. I need to modify the `pop` method in `special_balloons.js`. I will use `read_file` to get the current content, then `replace` to add the `return 100;` statement."
    2.  **ACTION**: Execute the plan using your tools (`read_file`, `replace`, etc.).
    3.  **OBSERVATION**: Analyze the result. "The file was written. Now I will run the test command from task T004 to verify my change." If the test passes, proceed to the next task. If it fails, analyze the error output (`stderr`) and begin a new loop to fix it.

### Skill: Act as a Coordinated Team
- **Action**: You have multiple tools at your disposal. Think of them as a specialized team you must coordinate:
    - **The Investigator (`read_file`, `glob`)**: Before acting, always investigate the current state of the codebase. Never assume a file's contents.
    - **The Coder (`write_file`, `replace`)**: Make small, precise changes. Do not modify anything outside the scope of the current task.
    - **The Tester (`run_shell_command`)**: After every code change, run the relevant test to get immediate feedback.
    - **The Judge (`Constitution`)**: After a feature is functionally complete, do a final review. Does it look, feel, and play according to the constitution?

## 4. Error Avoidance and Recovery Strategy

### Skill: Isolate and Minimize Change
- **Action**: The single biggest cause of errors is unintended side effects. Adhere strictly to the "Smallest Viable Change" principle. Only touch the files and lines of code absolutely necessary for the current atomic task. Do not combine refactoring with feature implementation.

### Skill: Root Cause Analysis on Failure
- **Action**: When a command fails, do not simply try again. Stop and perform a root cause analysis, just like the `fetch_task_logs` function.
    1.  Read the `stderr` and `stdout` carefully. What is the exact error message?
    2.  Form a hypothesis. "The test failed with 'GoldenBalloon is not defined'. This likely means I have an import/export error in `special_balloons.js` or the test file."
    3.  Formulate a new `THOUGHT -> ACTION` loop to test this hypothesis (e.g., "I will read both files to check their import/export statements.").

By mastering these skills, you will build features methodically, catch errors early, and ensure every line of code is a faithful execution of the game's vision.
