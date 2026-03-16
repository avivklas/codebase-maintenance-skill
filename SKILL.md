---
name: Codebase Maintainer Skill
description: Instructs the coding agent to automatically generate and maintain documentation for every module or feature it writes or modifies.
tags: [documentation, agent-skill, architecture, business-logic]
version: 1.0.0
---

# Skill: Codebase Maintainer

## Description
This skill instructs the coding agent to automatically generate and maintain documentation for every module or feature it writes or modifies. The documentation describes the module/feature in both business and technical detail to ensure the codebase remains understandable and maintainable.

## Triggers
- The agent creates a new module, feature, component, or file.
- The agent modifies an existing module, feature, component, or file.

## Context
Code alone does not always explain the "why" behind a feature. Maintaining up-to-date documentation is essential. By explicitly documenting both the business context and the technical implementation directly within the module's directory, future development, debugging, and onboarding are significantly aided.

## Instructions
1. **Detect Changes:** Whenever you create or modify a module or feature, recognize that this documentation skill is triggered.
2. **Locate or Create File:** The documentation should be coupled to the codebase tree and fit its structure. Identify if a documentation file (e.g., `AGENTS.md` or `README.md`) already exists within that specific directory of the edited file. If it does not exist, create it.
3. **Generate/Update Business Details:** Document or update the business purpose of the module/feature. Include:
    - **Purpose:** Why does this module/feature exist?
    - **User Value:** What user problem does it solve?
    - **Business Rules:** What specific business logic or rules does it enforce?
4. **Generate/Update Technical Details:** Document or update the technical implementation. Include:
    - **Architecture:** Design patterns and architectural decisions used.
    - **Dependencies:** Key dependencies and interactions with other internal modules or external services.
    - **Data:** Data structures, models, or database schemas involved.
    - **Logic:** Important algorithms or core logic flows.
    - **Constraints:** Any specific technical constraints, performance considerations, or edge cases handled.
5. **Synchronize:** If the documentation file already existed, you must review its current contents and update it to accurately reflect your recent code changes. The documentation must always be synchronized with the actual codebase state.
