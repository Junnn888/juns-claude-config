---
description: Recap the session's goal, the commits it made, what should now be different and how to see it
argument-hint: "[anything to focus on]"
disable-model-invocation: true
allowed-tools: Bash(git log:*), Bash(git status:*)
---

Focus: $ARGUMENTS

Re-brief the user on the commits made in this session, so they can pick the
work back up without rereading it. Take the goal, the decisions and the
checks from this conversation. Use `git log` to confirm each commit's hash
and message and to catch commits the user made themself, and `git status` to
name anything left uncommitted. Open no diffs and run no agents.

Use these labels, skipping any with nothing to say:

- **Goal:** the goal as agreed, including the user's corrections along the
  way.
- **What we did:** one line per commit in order: short hash, then what it
  does in plain words.
- **What should be different:** each effect as what the user does and what
  they would now see, then what should stay the same.
- **How to see it:** the page, command or file to open, with the login and
  data that show the change; each check that ran, who ran it and the result;
  what is untested and why.
- **Open:** follow-ups, known limits and anything left uncommitted.

Keep it to about 300 words. End when the brief ends, with no offer.
