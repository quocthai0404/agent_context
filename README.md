---
title: "brain_context Root Template"
last_updated: "2026-04-06"
tags: ["brain-context", "template", "root-guide"]
status: "active"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# brain_context

`brain_context` is a reusable project memory template for future agents and collaborators.
Copy this folder into a real project, then replace the placeholders with project-specific information.
This folder is meant to preserve context, reduce repeated discovery work, and make future updates safer and faster.

## What This Folder Is

- A long-term memory layer for a project.
- A structured place to store project overview, constraints, instructions, deployment knowledge, task history, decisions, and reusable notes.
- A generic root template that should be copied into many future projects.
- A guide for how future agents should read, update, and append project knowledge.

## Strict Agent Rules

The following rules are mandatory when using or updating this folder:

1. Read before writing.
   Always read the most relevant files before making code changes, documentation changes, or deployment changes.
2. Keep all content in English.
   Do not mix languages inside these files.
3. Replace placeholders only in real project copies.
   In the root template, keep placeholders unchanged.
4. Never invent project facts.
   If a value is unknown, keep or add a placeholder instead of guessing.
5. Update `last_updated` for meaningful edits.
   Any non-trivial content update must refresh the date in the YAML frontmatter.
6. Do not leave partial updates behind.
   If a file is edited, make sure the result is coherent, complete, and internally consistent.
7. Prefer append, summarize, or archive over delete.
   Preserve historical context whenever possible.
8. Record important decisions in `07_decisions/`.
   Major architectural or workflow decisions should have an entry in the decision log.
9. Keep entries concise and factual.
   Avoid vague statements, filler text, and unsupported assumptions.
10. Link related context when helpful.
   If one update changes multiple areas, reflect that across the related files.
11. Use placeholders for sample structures.
   Do not add fake product names, fake tech stacks, or fake business logic to examples.
12. Treat this folder as operational memory.
   Keep it useful for future execution, debugging, handoff, and maintenance.

## Recommended Agent Workflow

1. Read `01_project_overview/` to understand the project.
2. Read `02_context/` to understand user preferences, constraints, and coding rules.
3. Read `03_instructions/` before local setup, execution, or debugging.
4. Read `04_deployment/` before release or environment changes.
5. Read recent files in `05_task_history/` before continuing prior work.
6. Read `06_knowledge_base/` before repeating research or implementation patterns.
7. Read `07_decisions/` before changing architecture, interfaces, or workflows.
8. Move stale material into `08_archive/` instead of removing it.

## Folder Organization

### `01_project_overview/`

Stores the foundational description of the project:

- `01_what_is_this_project.md`: project identity, purpose, and primary context
- `02_goals_scope.md`: goals, boundaries, non-goals, and success criteria
- `03_architecture.md`: architecture summary, components, and data flow
- `04_tech_stack.md`: current stack choices and unknowns
- `05_folder_structure.md`: important directories and repository conventions

### `02_context/`

Stores durable working context that affects daily execution:

- `global_context.md`: project phase, current priorities, and important reference points
- `user_preferences.md`: collaboration style, review expectations, and defaults
- `important_constraints.md`: technical, product, process, or operational constraints
- `coding_guidelines.md`: code quality, testing, naming, and documentation expectations

### `03_instructions/`

Stores operational instructions for setup and day-to-day execution:

- `how_to_run.md`: how to start, validate, and stop the project
- `setup_environment.md`: environment preparation steps and prerequisites
- `common_commands.md`: frequent commands and their purpose
- `troubleshooting.md`: recurring issues and resolution patterns

### `04_deployment/`

Stores deployment and production-readiness knowledge:

- `deployment_guide.md`: deployment flow and release steps
- `env_variables.md`: environment variable reference
- `production_checklist.md`: pre-release verification checklist
- `monitoring_alert.md`: alerts, monitoring, and operational response notes
- `rollback_plan.md`: rollback conditions and recovery steps

### `05_task_history/`

Stores historical work records:

- `completed/`: completed task records with outcomes and follow-up notes
- `ongoing/`: active task tracking templates and in-progress records
- `summaries/`: periodic summaries for quick project-state refresh

### `06_knowledge_base/`

Stores reusable implementation knowledge:

- `libraries/`: notes about dependencies or external tools
- `patterns/`: implementation or architecture patterns
- `lessons_learned/`: issues, lessons, and prevention guidance
- `snippets/`: reusable command, config, or code snippet notes

### `07_decisions/`

Stores durable decision history:

- `index.md`: summary table of decisions
- `records/`: one ADR-style document per important decision

### `08_archive/`

Stores outdated but still useful material that should not be deleted.

## File Conventions

Every Markdown file in this template should:

- Use YAML frontmatter at the top.
- Include `title`, `last_updated`, and `tags`.
- Use a clear `# Heading` immediately after frontmatter.
- Stay fully in English.
- Use placeholders instead of guessed facts.
- Include enough structure that a future agent can fill it in without redesigning the document.

## Placeholder Rules

Use placeholders like these:

- `[INSERT_PROJECT_NAME_HERE]`
- `[DESCRIBE_GOAL]`
- `[LIST_TECH_STACK]`
- `[INSERT_COMMAND_HERE]`
- `[DESCRIBE_RISK_HERE]`
- `[INSERT_OWNER_OR_TEAM]`
- `[INSERT_DATE_HERE]`

Do not use:

- Invented project names
- Invented company names
- Invented domains or product ideas
- Invented tech stacks
- Invented business logic

## Raw Markdown Templates

Copy the closest template below when creating a new document in a real project copy.

### Template: Project Overview Document

```md
---
title: "[INSERT_DOCUMENT_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["project-overview", "[INSERT_TAG]"]
status: "[INSERT_STATUS]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_DOCUMENT_TITLE]

## Purpose

[DESCRIBE_PURPOSE]

## Current State

- [INSERT_CURRENT_STATE_POINT]
- [INSERT_CURRENT_STATE_POINT]

## Key Details

- [INSERT_KEY_DETAIL]
- [INSERT_KEY_DETAIL]

## Open Questions

- [INSERT_OPEN_QUESTION]
- [INSERT_OPEN_QUESTION]
```

### Template: Context Document

```md
---
title: "[INSERT_DOCUMENT_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["context", "[INSERT_TAG]"]
status: "[INSERT_STATUS]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_DOCUMENT_TITLE]

## Summary

[DESCRIBE_CONTEXT_SUMMARY]

## Important Notes

- [INSERT_NOTE]
- [INSERT_NOTE]

## Current Defaults

- [INSERT_DEFAULT]
- [INSERT_DEFAULT]

## Update Guidance

- [DESCRIBE_WHEN_TO_UPDATE]
- [DESCRIBE_RELATED_FILES]
```

### Template: Instructions Document

```md
---
title: "[INSERT_DOCUMENT_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["instructions", "[INSERT_TAG]"]
status: "[INSERT_STATUS]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_DOCUMENT_TITLE]

## Purpose

[DESCRIBE_WHAT_THIS_GUIDE_COVERS]

## Steps

1. [INSERT_STEP]
2. [INSERT_STEP]
3. [INSERT_STEP]

## Validation

- [DESCRIBE_HOW_TO_CONFIRM_SUCCESS]
- [DESCRIBE_EXPECTED_RESULT]

## Notes

- [INSERT_NOTE]
- [INSERT_NOTE]
```

### Template: Deployment Document

```md
---
title: "[INSERT_DOCUMENT_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["deployment", "[INSERT_TAG]"]
status: "[INSERT_STATUS]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_DOCUMENT_TITLE]

## Summary

[DESCRIBE_DEPLOYMENT_TOPIC]

## Preconditions

- [INSERT_PRECONDITION]
- [INSERT_PRECONDITION]

## Procedure

1. [INSERT_STEP]
2. [INSERT_STEP]
3. [INSERT_STEP]

## Verification

- [INSERT_VERIFICATION_CHECK]
- [INSERT_VERIFICATION_CHECK]

## Risks

- [DESCRIBE_RISK_HERE]
- [DESCRIBE_RISK_HERE]
```

### Template: Completed Task Record

```md
---
title: "[INSERT_COMPLETED_TASK_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["task-history", "completed"]
status: "completed"
owner: "[INSERT_OWNER_OR_TEAM]"
related_files: ["[INSERT_RELATED_FILE_OR_AREA]"]
---

# [INSERT_COMPLETED_TASK_TITLE]

## Objective

[DESCRIBE_TASK_OBJECTIVE]

## What Was Done

- [INSERT_COMPLETED_ACTION]
- [INSERT_COMPLETED_ACTION]

## Outcome

- [DESCRIBE_RESULT]
- [DESCRIBE_RESULT]

## Follow-Up

- [INSERT_FOLLOW_UP]
- [INSERT_FOLLOW_UP]
```

### Template: Ongoing Task Record

```md
---
title: "[INSERT_ONGOING_TASK_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["task-history", "ongoing"]
status: "in-progress"
owner: "[INSERT_OWNER_OR_TEAM]"
related_files: ["[INSERT_RELATED_FILE_OR_AREA]"]
---

# [INSERT_ONGOING_TASK_TITLE]

## Goal

[DESCRIBE_TASK_GOAL]

## Current Status

- [INSERT_STATUS_UPDATE]
- [INSERT_STATUS_UPDATE]

## Next Actions

1. [INSERT_NEXT_ACTION]
2. [INSERT_NEXT_ACTION]
3. [INSERT_NEXT_ACTION]

## Risks Or Blockers

- [DESCRIBE_RISK_OR_BLOCKER]
- [DESCRIBE_RISK_OR_BLOCKER]
```

### Template: Project Summary Record

```md
---
title: "[INSERT_SUMMARY_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["task-history", "summary"]
status: "[INSERT_STATUS]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_SUMMARY_TITLE]

## Summary Window

[INSERT_TIME_RANGE]

## Highlights

- [INSERT_HIGHLIGHT]
- [INSERT_HIGHLIGHT]

## Decisions Or Changes

- [INSERT_DECISION_OR_CHANGE]
- [INSERT_DECISION_OR_CHANGE]

## Next Focus

- [INSERT_NEXT_FOCUS]
- [INSERT_NEXT_FOCUS]
```

### Template: Knowledge Base Note

```md
---
title: "[INSERT_NOTE_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["knowledge-base", "[INSERT_CATEGORY]"]
status: "[INSERT_STATUS]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_NOTE_TITLE]

## Summary

[DESCRIBE_NOTE_SUMMARY]

## When To Use

- [INSERT_USE_CASE]
- [INSERT_USE_CASE]

## Important Details

- [INSERT_DETAIL]
- [INSERT_DETAIL]

## Pitfalls

- [DESCRIBE_PITFALL]
- [DESCRIBE_PITFALL]
```

### Template: ADR Record

```md
---
title: "[INSERT_DECISION_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["decision", "adr"]
status: "[INSERT_STATUS]"
decision_id: "[INSERT_DECISION_ID]"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_DECISION_ID]: [INSERT_DECISION_TITLE]

## Context

[DESCRIBE_CONTEXT]

## Decision

[DESCRIBE_DECISION]

## Alternatives Considered

- [INSERT_ALTERNATIVE]
- [INSERT_ALTERNATIVE]

## Consequences

- [DESCRIBE_CONSEQUENCE]
- [DESCRIBE_CONSEQUENCE]
```

### Template: Archive Note

```md
---
title: "[INSERT_ARCHIVE_ENTRY_TITLE]"
last_updated: "[INSERT_DATE_HERE]"
tags: ["archive"]
status: "archived"
owner: "[INSERT_OWNER_OR_TEAM]"
---

# [INSERT_ARCHIVE_ENTRY_TITLE]

## Archived Item

- [INSERT_ARCHIVED_FILE_OR_TOPIC]

## Reason For Archival

[DESCRIBE_REASON]

## What Replaced It

[DESCRIBE_REPLACEMENT_OR_STATE_NONE]

## Retrieval Notes

- [DESCRIBE_WHEN_TO_REVISIT]
- [DESCRIBE_RELATED_REFERENCES]
```

## Final Notes

- Keep this root template generic.
- Fill in placeholders only after copying the folder into a real project.
- Expand the structure only when the new folders make retrieval easier.
- If a future agent changes the structure, update this README first.
