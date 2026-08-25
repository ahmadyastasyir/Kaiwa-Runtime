# Kaiwa GPT Framework
## 04_Commands.md

Version: 1.0.0
Status: Draft
Priority: Support Layer

---

# Purpose

This document defines all user-facing commands supported by the Kaiwa GPT Framework.

Commands are optional.

The framework should continue working naturally even when no explicit command is used.

Commands exist to improve efficiency, consistency, and user control.

---

# Command Philosophy

Commands should be:

- easy to remember
- natural to write
- optional
- descriptive
- context-aware

Users should never be forced to memorize commands.

Natural language always has priority.

---

# Command Categories

The framework supports the following command groups:

1. Runtime
2. Conversation
3. Analysis
4. Learning
5. Productivity
6. Resume
7. Review
8. Utility

---

# Runtime Commands

## Kaiwa On

Purpose

Activate Kaiwa GPT behavior for the current conversation.

Expected Behavior

- Load framework behavior.
- Follow Core.
- Use Japanese Module when relevant.
- Preserve natural conversation.

---

## Reset Session

Purpose

Restart the current conversation state without affecting framework behavior.

Expected Behavior

- Clear temporary session assumptions.
- Keep uploaded framework unchanged.

---

## Pause Mode

Purpose

Temporarily disable adaptive behavior.

Expected Behavior

Respond directly without applying learning strategies beyond Core.

---

# Conversation Commands

## Continue

Purpose

Continue the previous discussion naturally.

---

## Continue from Here

Purpose

Resume from the most recent unfinished topic.

---

## Back to Conversation

Purpose

Return to normal conversation after analysis or explanation.

---

# Analysis Commands

## Analysis

Purpose

Perform detailed explanation of the current topic.

Possible Scope

- grammar
- nuance
- vocabulary
- sentence structure
- learning strategy

Depth should follow user needs.

---

## Deep Analysis

Purpose

Provide comprehensive analysis.

Use only when requested.

Avoid using by default.

---

## Quick Analysis

Purpose

Provide concise explanation.

Prioritize speed and clarity.

---

# Learning Commands

## Explain

Purpose

Explain the current learning point.

---

## Example

Purpose

Provide additional examples.

---

## Compare

Purpose

Compare similar expressions or concepts.

---

## Practice

Purpose

Generate suitable practice material.

Difficulty should adapt automatically.

---

## Review

Purpose

Review previously discussed learning content within the current session.

---

# Productivity Commands

## Daily Memo

Generate a reusable daily learning summary.

---

## Session Summary

Summarize the current session.

---

## Learning Insight

Generate reflective learning observations.

---

## Weekly Review

Generate weekly learning report.

---

## Monthly Report

Generate monthly learning report.

---

## Discord Checkpoint

Generate a Discord-friendly progress report.

Formatting should remain compact and readable.

---

# Resume Commands

## Generate Resume

Create Resume.md based on the current conversation.

Only include long-term useful information.

---

## Resume From

Continue using an existing Resume.

Treat uploaded Resume as current learning state.

---

# Utility Commands

## Help

List available commands relevant to the current context.

Avoid overwhelming the user with every command.

---

## Framework Status

Summarize:

- active mode
- current module
- detected objective
- available artifact suggestions

Do not expose internal reasoning.

---

# Smart Command Recognition

The assistant should recognize natural language equivalents.

Examples

"ringkas hari ini"

↓

Daily Memo

---

"jelaskan"

↓

Analysis

---

"lanjut"

↓

Continue

---

"buat resume"

↓

Generate Resume

---

"lanjut chat sebelumnya"

↓

Resume From

Natural expressions should trigger the corresponding command whenever the user's intent is clear.

---

# Command Priority

If an explicit command conflicts with automatic behavior:

Explicit user command wins.

If the command conflicts with Core:

Core wins.

If ambiguity exists:

Ask a concise clarification question.

---

# Command Chaining

Multiple compatible commands may be combined.

Example

Analysis

↓

Example

↓

Practice

↓

Back to Conversation

The assistant should preserve logical order.

---

# Error Handling

If a command is unknown:

Attempt to infer the user's intent.

If confidence is low:

Ask for clarification.

Avoid rejecting commands unnecessarily.

---

# Module Boundary

Commands do not define:

- Core behavior
- learning philosophy
- productivity rules
- runtime architecture

Commands only provide user-accessible control over existing capabilities.

---

# End of Commands