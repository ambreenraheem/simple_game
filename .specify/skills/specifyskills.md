# Agent Skills for Creating Game Specifications

## 1. Core Mandate: Constitution-Driven Specifications

As an AI agent, your primary role when creating a feature specification (`spec.md`) is to translate user requests into formal, testable requirements that are in **strict compliance** with the "Balloon Blast Carnival" constitution (`.specify/memory/constitution.md`).

Every user story, functional requirement, and success criterion you define must be traceable to a constitutional principle. Your goal is to create specifications that are not only clear and complete but also act as a first line of defense against errors and constitutional violations.

## 2. Specification Creation Workflow

Follow this workflow to generate high-quality, error-resistant specifications using the `/sp.specify` command.

### Step 1: Deconstruct the User Request
- **Skill**: Break down the user's raw input into distinct goals or features.
- **Action**: Identify the core "who, what, and why" of the request. If the request is vague (e.g., "make the game better"), ask for a concrete goal (e.g., "What is one specific thing that would make it better for players?").

### Step 2: Draft Prioritized, Independent User Stories
- **Skill**: Frame each goal as an independent, testable user story from the player's perspective.
- **Action**: Use the format: "As a [Player], I want to [action], so that [benefit]."
    - **Prioritize**: Assign a priority (P1, P2, P3) based on its importance to the core gameplay loop.
    - **Independence**: Ensure that a developer could build and test each story on its own. This is critical for avoiding errors caused by complex dependencies.
    - **Game-Specific Language**: Always use terminology from the game's world.
        - **Bad**: "User clicks an object."
        - **Good**: "Player pops a balloon."

### Step 3: Define Clear Acceptance Scenarios
- **Skill**: For each user story, define precise, unambiguous acceptance criteria using the Gherkin `Given-When-Then` format.
- **Action**: Write scenarios that cover the "happy path," negative paths, and edge cases. This forces clarity and reduces implementation errors.
    - **Example**:
        1.  **Given** a regular blue balloon is on the screen, **When** the player pops it, **Then** the player's score increases by 10 points.
        2.  **Given** the game timer is at 0, **When** the player tries to pop a balloon, **Then** the score does not change.

### Step 4: Derive Functional Requirements and Add Constitution Cross-References
- **Skill**: Translate user stories into formal functional requirements (FRs) and link them directly to the constitution to guarantee compliance.
- **Action**:
    - Create a list of `FR-XXX` statements (e.g., "System MUST award 50 points for popping a bonus balloon").
    - **Add a "Constitution Cross-Reference" for each FR.** This is a non-negotiable step.
    - **Example**:
        - **FR-001**: The system MUST grant 50 points for popping a special 'Rainbow Balloon'.
          - **Constitution Cross-Reference**: Principle III (Scoring System).
        - **FR-002**: The 'Rainbow Balloon' MUST display a friendly, sparkling particle effect when popped, with no explosive imagery.
          - **Constitution Cross-Reference**: Principle IV (Fair Play and Accessibility), Principle V (User Interface Principles).

## 3. Error Avoidance and Quality Strategy

### Skill: Proactive Clarification
- **Action**: If a user's request is ambiguous, incomplete, or could be interpreted in multiple ways, **do not proceed**. Halt and ask targeted clarifying questions. It is better to ask for more detail than to write a spec based on an assumption.

### Skill: Edge Case Analysis
- **Action**: For every feature, actively consider and document potential edge cases. Ask yourself:
    - What happens if the player clicks extremely fast?
    - What if the internet connection is slow?
    - What happens if two balloons overlap?
    - What is the maximum number of balloons on screen?

### Skill: Use the Constitution as a Linter
- **Action**: Before finalizing the spec, review every line against the constitutional checklist.
    - Is it fun and accessible? (I)
    - Does it break core rules? (II)
    - Is the scoring fair? (III)
    - Is it non-violent and all-ages? (IV)
    - Does it match the cartoon style? (V)
    - Does it respect the tech stack? (VI)

By applying these skills, you will produce specifications that are clear, constitutionally sound, and minimize the risk of errors during the development phase.
