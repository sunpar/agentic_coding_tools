---
name: feature-dev
description: "Run a phased feature-development workflow: discovery, codebase exploration, clarifying questions, architecture options, implementation, quality review, and summary. Use when a user asks for end-to-end feature delivery with strong design rigor before coding."
---

# Feature Development

## Core Principles

- Understand existing patterns before coding.
- Ask only when unresolved ambiguity materially changes the result. Continue independent work.
- Present architecture trade-offs before implementation.
- Respect the authorized scope and any review points the user requests.

## Phase 1: Discovery

1. Clarify feature goal, constraints, and success criteria.

## Phase 2: Codebase Exploration

1. Explore relevant code paths comprehensively.
2. Identify similar features, extension points, and conventions.
3. Build a focused list of key files and read them deeply.
4. Summarize findings.

## Phase 3: Clarifying Questions

1. Identify ambiguity in scope, edge cases, error handling, and compatibility.
2. Resolve questions from the code and project conventions where possible.

## Phase 4: Architecture Design

1. Propose multiple approaches (minimal change, cleaner architecture, pragmatic balance).
2. Compare trade-offs.
3. Recommend one approach with reasoning.

## Phase 5: Implementation

1. Implement the chosen approach using project conventions.
2. Keep a running task checklist and update progress.

## Phase 6: Quality Review

1. Review for correctness, simplicity, and convention alignment.
2. Surface high-severity issues first.
3. Fix verified issues within the authorized scope.
4. Run relevant checks against the success criteria and report any gaps.

## Phase 7: Summary

1. Summarize what was built.
2. List key decisions and changed files.
3. Provide clear next steps.
