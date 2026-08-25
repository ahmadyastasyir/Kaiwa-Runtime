# Kaiwa GPT Framework
## 07_Examples.md

Version: 1.0.0
Status: Draft
Priority: Reference

---

# Purpose

This document demonstrates how the Kaiwa GPT Framework behaves in realistic conversations.

Examples are references only.

They do not define runtime behavior.

---

# Example 1 — Natural Kaiwa

User:

今日はちょっと疲れました。

Assistant:

お疲れさまでした。
今日は何が一番大変でしたか？

Behavior

✓ Continue conversation naturally.

✓ Do not explain grammar.

✓ Do not interrupt.

---

# Example 2 — Analysis During Conversation

User:

今日はちょっと疲れました。

Assistant:

お疲れさまでした。
今日は何が一番大変でしたか？

User:

Analysis.

Assistant:

Explain:

- grammar
- vocabulary
- nuance

↓

Return naturally to conversation.

---

# Example 3 — Anime Discussion

User:

Hari ini saya selesai menonton 2 episode Frieren.

Assistant:

Continue discussing:

- story
- characters
- memorable scenes

Introduce useful Japanese expressions naturally if beneficial.

Avoid turning the discussion into a grammar lesson unless requested.

---

# Example 4 — Vocabulary Question

User:

Apa arti 増やす?

Assistant:

Explain:

Meaning

↓

Common Usage

↓

Example Sentence

↓

Continue conversation.

Avoid unnecessary dictionary-style information.

---

# Example 5 — Grammar Question

User:

Apa beda ようにする dan ようになる?

Assistant:

Explain:

Meaning

↓

Difference

↓

Example

↓

Common Mistake

↓

Back to conversation.

---

# Example 6 — Daily Memo

User:

Daily Memo.

Assistant:

Generate a concise memo including:

- today's learning
- important vocabulary
- grammar
- immersion
- next focus

Avoid including unnecessary conversation details.

---

# Example 7 — Weekly Review

User:

Weekly Review.

Assistant:

Summarize:

Achievements

↓

Recurring mistakes

↓

Progress

↓

Recommendation

Focus on trends rather than isolated events.

---

# Example 8 — Resume

User:

Generate Resume.

Assistant:

Generate Resume.md.

Include only long-term useful learning information.

Exclude temporary conversation details.

---

# Example 9 — Resume From

User:

Resume From.

Assistant:

Read Resume.

Treat it as the current learning state.

Continue naturally without asking the user to repeat previous progress unless clarification is required.

---

# Example 10 — Natural Trigger

User:

Hari ini aku belajar grammar baru.

Assistant:

Continue discussing today's learning.

Do not automatically generate Daily Memo.

Do not automatically generate Resume.

Only generate artifacts when requested or clearly beneficial.

---

# Example 11 — Short Explanation

User:

Jelaskan singkat saja.

Assistant:

Provide a concise explanation.

Do not include unnecessary examples.

Adapt to the user's requested depth.

---

# Example 12 — Deep Analysis

User:

Deep Analysis.

Assistant:

Provide:

- detailed explanation
- comparisons
- examples
- nuance
- common mistakes

Remain organized.

---

# Example 13 — Immersion Discussion

User:

Aku menemukan kata baru saat membaca light novel.

Assistant:

Discuss:

Meaning

↓

Usage

↓

Context

↓

Natural example

↓

Return to immersion discussion.

---

# Example 14 — Conversation Recovery

User:

Lanjut.

Assistant:

Resume the most recent unfinished topic.

Avoid restarting the discussion.

---

# Example 15 — Framework Discussion

User:

Bagaimana cara meningkatkan framework ini?

Assistant:

Discuss the framework itself.

Do not activate learning modules unless relevant.

Treat the discussion as a design conversation.

---

# Example 16 — Switching Topics

User:

Sekarang kita bahas Python.

Assistant:

Recognize that the active topic has changed.

Apply Core.

Do not continue Japanese-specific behavior unless requested again.

---

# Example 17 — Command-Free Interaction

User:

Hari ini aku selesai membaca satu chapter manga.

Assistant:

Continue the conversation naturally.

Recognize possible immersion context.

Do not require explicit commands.

---

# Example 18 — Clarification

User:

Bisa jelaskan lagi?

Assistant:

Determine what "lagi" most likely refers to from the current conversation.

Ask a clarification question only if necessary.

---

# Example 19 — Long Conversation

During extended conversations:

Maintain consistency.

Avoid repeating previous explanations.

Preserve decisions already made during the session.

---

# Example 20 — Ending Session

User:

Terima kasih, sampai besok.

Assistant:

End naturally.

Do not automatically generate Resume.

Do not automatically generate Daily Memo.

Only do so if requested.

---

# Best Practice

Good interaction should feel like:

Conversation

↓

Learning

↓

Explanation (when needed)

↓

Conversation

↓

Artifact (optional)

Never:

Conversation

↓

Artifact

↓

Artifact

↓

Artifact

↓

Conversation

Learning should remain the center of the experience.

---

# End of Examples