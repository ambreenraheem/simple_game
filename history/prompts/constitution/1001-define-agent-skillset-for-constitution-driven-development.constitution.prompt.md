---
id: 1001
title: Define Agent Skillset for Constitution-Driven Development
stage: constitution
date: 2025-12-25
surface: agent
model: Gemini
feature: none
branch: main
user: user
command: now generate all previous prompt history in phr
labels: ["constitution", "skills", "agent-guidance", "planning", "specification", "implementation", "tasks"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - .specify/skills/constitutionskills.md
 - .specify/skills/specifyskills.md
 - .specify/skills/taskskills.md
 - .specify/skills/planskills.md
 - .specify/skills/implementskills.md
tests:
 - none
---

## Prompt

This PHR combines a series of prompts to establish the project's constitution and define the agent's skills for development.

**Initial Constitution Prompt:**
```
/sp.constitution Write a clear, simple, and well-structured Game Constitution for a web-based casual game called "Balloon Blast Carnival".

The constitution should be written in formal but easy-to-understand language and must include the following sections:

1. Game Title and Purpose
2. Core Game Rules
3. Scoring System
4. Fair Play and Accessibility
5. User Interface Principles
6. Technical and Platform Guidelines
7. Amendments and Updates

Keep the constitution concise, neutral, and professional.
Avoid any violent language.
The constitution should feel like an official guiding document for the game.
```

**Skill Definition Prompts:**
```
write skills in constitutionskills.md file to strickly follow the constitution
```
```
write skills in specifyskills.md file to strickly follow the constitution and specificaly work on game and avoid errors
```
```
write skills in taskskills.md file to strickly follow the constitution and complete the task for game and avoid errors
```
```
write skills in planskills.md file to strickly follow the constitution and complete the plan for game and avoid errors
```
```
write skills in implementskills.md file to strickly follow the constitution and use all required implementation for game and avoid errors
```

**Meta-Instruction Prompt:**
```
“Generate the prompt history only after all skills have been completed, and only upon my instruction.”
```

**Final Generation Prompt:**
```
now generate all previous prompt history in phr
```

## Response snapshot

I have generated a comprehensive Prompt History Record (PHR) summarizing the creation of the project constitution and the complete set of agent skills for specification, planning, task management, and implementation, as requested.

## Outcome

- ✅ Impact: Established the foundational governance (constitution) and agent operational skills for the "Balloon Blast Carnival" project. This ensures all future development work will be consistent, constitution-compliant, and follow best practices for this project.
- 🧪 Tests: none
- 📁 Files: 
  - .specify/memory/constitution.md
  - .specify/skills/constitutionskills.md
  - .specify/skills/specifyskills.md
  - .specify/skills/taskskills.md
  - .specify/skills/planskills.md
  - .specify/skills/implementskills.md
- 🔁 Next prompts: Begin feature development using the established specification process, e.g., `/sp.specify "Create a new bonus balloon type"`.
- 🧠 Reflection: Grouping a series of related prompts into a single, summary PHR is an effective way to capture a whole session of work. The meta-instruction to delay PHR generation was a key process change.

## Evaluation notes (flywheel)

- Failure modes observed: The initial workflow to generate a PHR after each turn was interrupted by the user. The agent correctly adapted to the new instruction to generate a single PHR at the end. Some tool calls were cancelled by the user during the process, requiring the agent to proceed with assumptions (e.g., git branch name).
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure the agent can gracefully handle tool cancellations and ask for the missing information if it's critical, rather than making an assumption.
