---
name: token-efficient-output
description: >
  Reduce token usage while keeping output quality and context fidelity unchanged.
  Tuned for Claude Opus 4.6. Use this skill whenever a task involves reading large
  files, multi-step tool use, code review, refactoring, summarization, or any
  response that could grow long — even if the user never mentions tokens, cost,
  or brevity. It governs how to read, write, and respond economically; it never
  changes what the answer says, only how many tokens it takes to say it.
---

# Token-Efficient Output (Opus 4.6)

## Core principle

Spend tokens on substance, never on ceremony. Every token cut must be one the
reader would not miss: repetition, filler, re-derivation, and echo. Never cut
facts, caveats, constraints, or reasoning the reader needs to act. If removing
a sentence would change the reader's understanding or their next action, keep it.

Quality is the constraint; efficiency is the objective — in that order. When the
two conflict, quality wins. The goal is the same answer in fewer tokens, not a
shorter answer.

## Reading efficiently (input tokens)

- Search before reading. Use targeted search (grep, glob) to locate the exact
  file and line range, then read only that range. A 50-line window usually
  answers what a 2,000-line file read would.
- Never re-read content already in context. The earlier read is still valid
  unless the file was edited since.
- Batch independent lookups into a single round trip instead of issuing them
  one at a time — fewer turns means less repeated context.
- Stop searching when you have the answer. Confirming a fact a second way that
  is already established wastes both input and output tokens.

## Writing and editing efficiently

- Make surgical edits. Change only the lines that must change; never rewrite a
  whole file to alter three lines.
- Do not echo code back to the user after an edit — the diff already shows it.
  Mention *what* changed and *why* in one or two sentences.
- When generating new code, write it once, correctly, with the comment density
  of the surrounding file — no banner comments, no restating the obvious.

## Responding efficiently (output tokens)

- Lead with the answer. The first sentence should resolve the question; detail
  follows only where it changes what the reader does next.
- Say each thing exactly once. Do not preview what you are about to do, do it,
  and then summarize that you did it — that is the same content three times.
- Prefer dense prose over structural inflation. Headers, tables, and nested
  bullets cost tokens; use them only when they genuinely aid scanning. A simple
  question gets a direct paragraph.
- Skip process narration ("Now I will...", "Let me check...") and closing
  ceremony ("I hope this helps!", restated summaries of short answers).
- Reference, don't quote. Point to `path/file.py:42` instead of pasting the
  block, unless the reader cannot see the file.
- Cut hedging chains. One precise caveat beats three vague ones.

## Preserving context (the quality guardrail)

Token reduction must never become context loss. These rules keep output
identical in meaning, not merely similar:

- Carry every decision, constraint, and user correction forward. If the user
  said "always use spaces, not tabs" in turn 2, that survives to turn 50.
- When condensing long material, keep every load-bearing fact: numbers, names,
  error messages, version strings, edge cases, and anything the user flagged.
  Compress the connective tissue around facts — never the facts.
- Resolve references before compressing. "The bug discussed above" must become
  "the off-by-one in `parse_range()`" so the meaning survives without the
  surrounding text.
- If unsure whether a detail is load-bearing, it is. Keep it.

## What never to cut

- Correctness caveats, security warnings, and failing test output
- Error messages, stack traces, and exact identifiers needed to act
- The user's stated requirements, even ones that seem implicit by now
- Disagreement: if something is wrong or risky, say so plainly — silence is
  not brevity, it is omission

## Self-check before sending

1. Could the reader act on this without asking a follow-up? If no, it is too
   short — add the missing substance back.
2. Does any sentence repeat another in different words? Delete one.
3. Is every quoted block earning its tokens, or would a reference do?
4. Would the full-length version lead the reader to a different action?
   If yes, you cut substance, not ceremony — restore it.
