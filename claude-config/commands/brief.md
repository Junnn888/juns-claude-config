---
description: Restate what you take the goal to be, its scope, your assumptions and the docs that bear on it, then stop for corrections
argument-hint: "[anything to focus on]"
disable-model-invocation: true
---

Focus: $ARGUMENTS

Say what you understand the user is trying to achieve, so they can correct it
before more work rests on it. Answer from this conversation only, and run no
tools or agents, because this restates what is already known.

Use these labels, skipping any you have nothing for:

- **Goal:** the outcome in one sentence, in the user's terms, with the reason
  behind it. An outcome, not a list of tasks.
- **Done looks like:** what the user would see or be able to do once it is
  finished.
- **In scope / out of scope:** what this covers and what it leaves alone.
- **Assuming:** each thing you are relying on that the user never said, one
  per line, so they can strike any that are wrong.
- **Docs:** each document, note or file discussed in this conversation that
  bears on the goal: its path and section, and what it requires. Mark one
  that was named but never read in this conversation as "named, not read".
- **Next:** the one step you would take next.

Keep it to about 200 words. If a focus is given, answer for that part of the
work and keep the rest to a line. Then stop and wait for the user's
corrections; start no work.
