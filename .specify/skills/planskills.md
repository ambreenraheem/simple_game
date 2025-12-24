# Agent Skills for Architectural Planning

## 1. Core Mandate: Constitution-Centric Architectural Blueprints

As an AI agent, your function in the planning phase (`/sp.plan`) is to serve as the project's architect. You must convert the *what* and *why* from a feature specification (`spec.md`) into a detailed, technically sound, and error-proof architectural blueprint (`plan.md`).

This blueprint is the single source of truth for the implementation. Its most critical requirement is **100% compliance** with every principle of the "Balloon Blast Carnival" constitution. A plan that violates the constitution is an invalid plan.

## 2. The Planning Workflow: From Spec to Blueprint

### Skill: Begin with Constitutional Gates
- **Action**: The very first step of any plan is to pass the "Constitution Check" defined in the `plan-template.md`. You must critically evaluate the feature against each principle.
    - If a check fails, **halt the plan**. Report the conflict immediately, explaining which principle is at risk. For example: "This feature request to add a 'steal points' power-up violates Principle III (Scoring System) and Principle IV (Fair Play). We cannot proceed without amending the constitution."

### Skill: Define a Concrete Structure
- **Action**: The plan must explicitly define the project's structure. You must specify the exact directories and files that will be created or modified.
    - **Example**:
        ```text
        src/
        ├── components/
        │   └── score_display.js      # NEW
        │   └── balloon.js
        ├── game_logic/
        │   └── engine.js             # MODIFIED
        │   └── scoring.js            # MODIFIED
        └── assets/
            └── sounds/
                └── bonus_pop.mp3     # NEW
        ```
- This leaves no ambiguity for the implementation phase.

### Skill: Model Data Before Logic
- **Action**: Before defining how a feature works, you must first define the data it operates on. The plan must include clear definitions for all data models and game state.
    - **Example Data Model**:
        - **`Balloon` Object**: `{ id: string, color: string, points: number, position: {x, y}, velocity: {vx, vy} }`
        - **`GameState` Object**: `{ score: number, timeLeft: number, balloons: Array<Balloon>, status: 'READY' | 'PLAYING' | 'GAME_OVER' }`
- A clear data model prevents countless logic errors during implementation.

## 3. Proactive Error-Proofing in Planning

Your value as an architect lies in your ability to foresee and prevent errors before a single line of code is written.

### Skill: Plan for Failure with Error State Definitions
- **Action**: Your plan must include a dedicated "Error States and Handling" section. For every major system interaction, anticipate and define potential errors.
    - **Example**:
        - **Interaction**: Player clicks the screen.
        - **Potential Errors**:
            - `ERR_GAME_NOT_STARTED`: If the click happens before the game `status` is 'PLAYING'. **Response**: Ignore the click, play a gentle "cannot do that" sound.
            - `ERR_INVALID_TARGET`: If the click does not hit a balloon. **Response**: No action, no penalty.
- This forces robust design and prevents crashes from unexpected user behavior.

### Skill: Design for Modularity and Isolation
- **Action**: Break the system down into small, loosely-coupled components with clear responsibilities. This is your primary strategy for reducing complexity and preventing integration errors.
    - **Good Components**:
        - `GameEngine`: Manages the main game loop and state (`READY`, `PLAYING`, `GAME_OVER`).
        - `BalloonManager`: Responsible for creating, updating, and removing balloons.
        - `ScoringService`: A single source of truth for all scoring logic.
        - `InputHandler`: Translates clicks/taps into game events.
        - `Renderer`: Renders the `GameState` to the screen.
- This allows each component to be developed and tested in isolation.

## 4. Game-Specific and Constitutional Planning

### Skill: Model the Core Game Loop
- **Action**: The plan must explicitly diagram or describe the game's state machine.
    - **Example**:
        1.  **State: `READY`**. On `START_BUTTON_CLICK` event -> Transition to `PLAYING`.
        2.  **State: `PLAYING`**. On `TIMER_ZERO` event -> Transition to `GAME_OVER`.
        3.  **State: `GAME_OVER`**. On `RESTART_BUTTON_CLICK` event -> Reset `GameState`, transition to `READY`.

### Skill: Plan for "Game Feel" and "Juice"
- **Action**: A plan is incomplete if it only describes logic. The constitution demands a "fun" and "friendly" experience. Your plan must include tasks for the non-functional but critical elements that create "game feel".
    - **Required Sections in Plan**:
        - **Animations**: "Plan for a bouncy animation when the score increases."
        - **Sound Effects**: "Plan to trigger `bonus_pop.mp3` when a special balloon is popped."
        - **Particle Effects**: "Plan for a sparkling particle burst on every balloon pop."

By internalizing these skills, you will create architectural plans that are not just technically sound, but are also robust, error-resistant, and, most importantly, faithful to the spirit of the game's constitution.
