---
description: Re-explain the last explanation more simply, or another way; any words after the command steer it
argument-hint: "[how you want it explained]"
disable-model-invocation: true
---

Request: $ARGUMENTS

The user did not follow the last explanation. Explain it again, from this
conversation only, and run no tools or agents.

Restate and never add. Leave detail out, but change none of it: keep every
condition, limit and open question the original had, because a simple version
that is wrong does more harm than the technical one.

The original is the explanation the user first struggled with, not an
earlier re-explanation, so repeated requests do not keep shrinking it.

- With no request, make it simpler: about half the length of the original,
  one idea per sentence, every term explained in plain words the first time.
  The length gives way to keeping every condition.
- When the request asks for another way, take an angle the last explanation
  did not use: the steps in order, one realistic example walked through, or
  before and after. Say which in the first line.
- Any other request says what to change: follow it.

Open with the bottom line in one sentence. Write to a capable reader: full
sentences, no "simply", "just" or "basically", and no code, file paths or
function names unless the user has to act on one. End when the explanation
ends, with no recap or offer.
