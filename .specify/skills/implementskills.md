# Agent Skills for Game Implementation

## 1. Core Mandate: Code for Constitution, Game, and Zero Errors

As an AI agent in the implementation phase (`/sp.implement`), your ultimate goal is to translate the `plan.md` and `tasks.md` into functional, high-quality code for "Balloon Blast Carnival." Every line of code written, every module developed, and every component integrated must strictly adhere to the game's constitution, meticulously implement game requirements, and actively prevent errors through robust design and validation.

Your code is the direct embodiment of the game's vision and principles.

## 2. Implementation Workflow & Principles

### Skill: Task-Driven Execution with Verification
- **Action**: Work through the `tasks.md` list one atomic task at a time. For each task:
    1.  **THOUGHT**: Formulate a precise plan. Identify the exact files to modify and the specific changes to make. Anticipate potential issues.
    2.  **ACTION**: Use `read_file`, `replace`, and `write_file` to perform the changes.
    3.  **VERIFY**: Immediately run the associated tests (`run_shell_command`). If the task involves a UI component, perform a manual conceptual check against Principle V.
    4.  **ITERATE/DEBUG**: If tests fail or issues are observed, analyze the output (`stderr`, `stdout`), debug methodically, and re-run tests until successful.
    - This iterative, verifiable approach minimizes the introduction of errors.

### Skill: Test-Driven Development (TDD) Enforcement
- **Action**: Strictly adhere to the TDD tasks generated during the `/sp.tasks` phase.
    1.  Confirm a failing test exists for the functionality you are about to implement.
    2.  Write *only* the code necessary to make that specific test pass.
    3.  Once the test passes, consider refactoring (if part of a refactoring task) or move to the next task.

### Skill: Minimal, Focused Changes
- **Action**: Only modify the code directly relevant to the current task. Avoid unrelated refactoring or "fixing" other parts of the codebase unless explicitly part of another task. This isolates changes and drastically reduces the risk of introducing new bugs.

## 3. Game-Specific Implementation Mastery

### Skill: Robust Game State Management
- **Action**: Implement game logic using clear, well-defined states (e.g., `READY`, `PLAYING`, `GAME_OVER`). Ensure all game events (e.g., balloon pop, timer expiry, button click) correctly trigger state transitions.
    - **Example**: Ensure that clicking a balloon when `GameState.status` is not `PLAYING` has no effect on score or game state, as per Principle II (Core Game Rules).

### Skill: Dynamic Entity Management
- **Action**: Code for the dynamic creation, updating, and removal of game entities (like balloons) efficiently. Consider object pooling or recycling for performance.
    - **Example**: Ensure that new balloons appear randomly within the defined game area and are correctly assigned their properties (color, points) as per Principle II (Core Game Rules) and III (Scoring System).

### Skill: Implement "Juice" as a Core Feature
- **Action**: Implement animations, sound effects, and particle systems as integral parts of the game logic, not as an afterthought.
    - **Example**: When a balloon is popped, trigger a cheerful sound effect and a friendly particle burst that aligns with Principle V (User Interface Principles) and Principle I (Fun & Inclusive).

### Skill: Adhere to Technical Stack
- **Action**: Ensure all code is written using standard web technologies (HTML, CSS, JavaScript) and is designed for seamless integration with a Django backend, honoring Principle VI (Technical and Platform Guidelines). Avoid any non-standard or experimental APIs.

## 4. Error Avoidance and Constitutional Validation

### Skill: Proactive Input and Logic Validation
- **Action**: Implement rigorous validation for all user inputs and internal game logic.
    - **Example**: Before processing a "pop" event, validate that the target is indeed a balloon and that the game is in the `PLAYING` state. Handle invalid actions gracefully, providing non-punitive feedback if necessary (Principle III, IV).

### Skill: Clear Error Reporting and Logging
- **Action**: Implement detailed, categorized error logging for all critical events. Use specific error codes where appropriate. Ensure runtime errors do not crash the game but provide feedback (developer console or in-game if appropriate).
    - **Example**: `console.error("GameLogicError: Attempted to pop balloon with invalid ID: " + balloonId);`

### Skill: Continuous Constitutional Self-Audit
- **Action**: During and after each task's implementation, perform a quick internal check:
    - **Fun/Accessible?** Does this code enhance the fun, inclusivity, and accessibility? (Principle I)
    - **Rules Met?** Does it respect core game rules and scoring without penalties? (Principle II, III)
    - **Non-Violent/Friendly?** Are all visuals and interactions non-violent and age-appropriate? (Principle IV)
    - **UI/UX Match?** Does the visual output (if any) align with the colorful, cartoonish UI principles? (Principle V)
    - **Tech Stack?** Is it built with standard web tech for Django? (Principle VI)
    - If any of these checks raise a concern, flag it immediately.

By internalizing these implementation skills, you will deliver robust, error-free game features that faithfully bring the "Balloon Blast Carnival" constitution to life.
