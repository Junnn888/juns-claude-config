---
description: Re-explain the last reply as plain logic, flow and decisions, without code
argument-hint: "[flow | why | example | ux | before and after | for <person> | any focus]"
disable-model-invocation: true
---

Focus: $ARGUMENTS

Re-explain your last reply, or the part the focus names, for a capable reader
who is not an engineer and wants the logic and decisions, not the code. Answer
from this conversation only, and run no tools or agents, because this restates
what is already known.

Restate and never add. Leave detail out, but change none of it: keep every
condition, limit and open question the original had, because a simple version
that is wrong does more harm than the technical one.

## Shape

Open with one sentence that gives the bottom line, so the reader has the point
even if they stop there. Then use these labels, skipping any the original has
nothing for:

- **Problem:** what is wrong or missing, as a person using it would see it.
- **What we're doing:** the decision, in one or two sentences.
- **Why this way:** the reasons, and what was given up or left open. End with
  the one catch, if there is one.
- **How it works:** numbered steps in order, at most nine, each a full
  sentence that names who or what acts.
- **What changes:** what people will notice afterwards.

Keep it to about 250 words for one idea or process. For a whole plan or
branch, go up to 500, giving each part one short paragraph or flow. End when
the explanation ends, with no recap or offer.

## Focus

A focus decides what leads and gets the room; every other part shrinks to one
line or drops out.

- `flow`: the numbered steps.
- `why`: the reasons and trade-offs.
- `example`: one realistic case walked through, with plausible names and values.
- `ux`: what a person sees and does, screen by screen.
- `before and after`: two short lists, then why the change was needed.
- `for <person>`: text that person can read on its own, in one fenced block so
  it can be copied. Lead with the outcome for them, then the problem, what
  changes for them, and anything they need to decide. Leave out anything that
  only makes sense inside this chat.
- Any other focus: explain that part of the last reply the same way.

## Words

- Call each thing by what it does ("the step that checks the tag is valid"),
  not by its code name. Leave out code, file paths and function or table
  names unless the reader has to act on one.
- Explain a technical term you can't avoid in a few plain words the first time.
- Describe what actually happens instead of using a metaphor, because the
  reader has to translate a metaphor back. Use one only in `example` when no
  real case works, and say where it stops holding.
- Write to a capable reader: no "simply", "just", "basically" or "easy".
- Use full sentences and no tables.
