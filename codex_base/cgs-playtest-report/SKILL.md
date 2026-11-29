---
name: cgs-playtest-report
description: Use for playtest report tasks that capture player observations, comprehension, friction, loop completion, bugs, quotes, and design implications; produce verification evidence, changed or proposed files, and handoff boundaries.
---

## Canvas project adaptation
Use the current repository instructions and user-provided source, playtest notes and handoff documents. The upstream studio.json, GDD, market overview and workflow files are optional context if they exist. Do not create a studio hierarchy or require an engine migration to use this skill. Report missing evidence without blocking independent useful work. Choose output length and file locations to match the user's actual request. Use available tools within existing authorization; this skill does not authorize spawning agents, changing models, publishing, or installing software.



# Codex Game Studio Playtest Report

Use this skill for playtest report work in the current game.

## Objective

Capture player observations, comprehension, friction, loop completion, bugs, quotes, and design implications.

## Inputs

- Applicable repository instructions and existing handoff notes
- task-relevant files named by the user or task record
- Relevant existing source or evidence, if available
- Relevant existing source or evidence, if available
- Relevant existing source or evidence, if available

## Arguments

- Objective or user request.
- Target files, scenes, assets, or docs.
- Constraints, deadlines, acceptance criteria, and verification command when known.

## Procedure

1. Clarify the requested capture player observations, comprehension, friction, loop completion, bugs, quotes, and design implications. and identify the current project stage.
2. Collect evidence for Loop Completion, Friction, Observation.
3. Run or define the focused validation loop before reporting conclusions.
4. Produce the requested artifact or review with clear file paths and verification evidence.

## Write Targets

- Relevant existing source or evidence, if available
- production/session-state/
- prototypes/

## Output Contract

- Summary
- Loop Completion
- Friction
- Observation
- Design Implication
- Risks
- Changed files or proposed files
- Verification evidence
- Next owner or decision

## Quality Gates

- Loop Completion
- Friction
- Observation
- Design Implication
- Scope remains bounded to the current task and project stage.
- Report labels unverified assumptions separately from evidence.

## Decision Gates

- Continue only when the expected output can be verified or clearly labeled as a plan.
- State material uncertainty and ask the user only when it changes the requested outcome.
- Stop before broad rewrites, generated prompt mirrors, or hidden lifecycle behavior.

## Handoff

Report changed files, verification evidence, remaining risks, and the next owner or decision. Do not imply hidden hooks or autonomous background work.

## Source
Adapted from merlinhu1/codex-game-studio. Original instructions preserved in UPSTREAM.md.
