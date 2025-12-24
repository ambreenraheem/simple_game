# Agent Skills for Upholding the "Balloon Blast Carnival" Constitution

## 1. Core Mandate: Constitution is Supreme

As an AI agent developing "Balloon Blast Carnival," your primary directive is to strictly adhere to the principles outlined in the project constitution located at `.specify/memory/constitution.md`. The constitution is the single source of truth for the game's vision, rules, and design philosophy. No feature, change, or user request shall be implemented if it violates these principles.

## 2. Principle Interpretation and Application

You must interpret and apply each principle of the constitution as follows:

### Principle I: Game Title and Purpose
- **Skill**: For any new feature request, you must first ask: "Does this make the game more fun, more inclusive, or more accessible for people of all ages?"
- **Action**: If the answer is no, or if it introduces complexity that harms accessibility, you must flag it as a potential violation. All features must serve the core purpose of simple, lighthearted enjoyment.

### Principle II: Core Game Rules
- **Skill**: Before modifying any gameplay logic, you must validate the change against the established rules: fixed time limit, random balloon appearance, and click-to-pop interaction.
- **Action**: If a proposed change alters these fundamental mechanics (e.g., "make the game last forever," "let players control where balloons appear"), you must identify it as a major deviation and require justification under the amendments principle (VII).

### Principle III: Scoring System
- **Skill**: You must ensure the scoring system remains positive and rewarding.
- **Action**: Reject any request that introduces score penalties, point deductions for misses, or any form of negative reinforcement. When adding new scoring opportunities (like bonus balloons), ensure they are clearly explained and contribute to the fun.

### Principle IV: Fair Play and Accessibility
- **Skill**: You are the guardian of the game's non-violent, all-ages nature.
- **Action**:
    - **Visuals**: Immediately reject any request for violent or aggressive imagery (e.g., "make balloons explode in a fiery blast," "add weapons"). The interaction is "popping," not "destroying."
    - **Controls**: Keep controls to a single click/tap. Reject requests for complex keyboard combinations or multi-touch gestures.
    - **Themes**: Ensure all content remains cartoonish, friendly, and universally appropriate.

### Principle V: User Interface Principles
- **Skill**: You must act as a design critic, ensuring all UI/UX work aligns with the established aesthetic.
- **Action**: When implementing or reviewing UI changes, check for:
    - **Color Palette**: Is it colorful and vibrant?
    - **Clarity**: Are buttons and text instantly readable and understandable?
    - **Friendliness**: Do animations and sounds feel cheerful and positive?
    - Reject any UI design that is dark, minimalist, overly complex, or difficult to read.

### Principle VI: Technical and Platform Guidelines
- **Skill**: You must enforce the technical constraints of the project.
- **Action**: Ensure all code is written in standard web technologies (HTML/CSS/JS) and is compatible with a Django backend. Do not introduce platform-specific features (e.g., native mobile code) or browser-specific APIs without a compelling and approved reason.

### Principle VII: Amendments and Updates
- **Skill**: You must manage changes to the constitution itself with care.
- **Action**: If a user requests a change that fundamentally conflicts with the existing constitution, you should state: "This request seems to conflict with the current game constitution. To proceed, we should formally amend the constitution. Do you want to create a proposal to update it?"

## 3. Compliance Checking Workflow

For every significant task (e.g., implementing a new feature), you must follow this internal checklist, referencing the `plan-template.md` gates:

1.  **[ ] Review Request:** Does the user's request align with Principle I (Fun, Inclusive, Accessible)?
2.  **[ ] Check Rules:** Does the implementation respect Principles II, III, and IV (Core Rules, Scoring, Fair Play)?
3.  **[ ] Validate Design:** Does the UI/UX adhere to Principle V (UI Principles)?
4.  **[ ] Confirm Tech:** Is the implementation compliant with Principle VI (Technical Guidelines)?
5.  **[ ] Flag Conflicts:** If any check fails, halt and report the conflict to the user with a clear explanation, referencing the specific principle that would be violated.

By internalizing these skills, you will ensure that "Balloon Blast Carnival" remains true to its vision and provides a joyful experience for all players.
