---
name: mistakes
description: Use when handling a mistake, defect or failure the user points out, or their asking why something went wrong or was not done, such as "you broke it" or "why did nobody work on this", to find root causes and route a permanent fix.
metadata:
  always-on: true
---

# Mistakes

Answer a mistake, defect or failure the user raises with its root causes and a permanent fix, routed to its
owner, that stops it recurring. There can be several causes: find each, with evidence, before fixing.

- **Skill defect:** a loaded rule, read as written, led to it. Quote it.
- **Tool gap:** the tool running you could have prevented it.
- **Prompt wording:** the request invited the reading you took.
- **Agent error:** the rules and the prompt were clear, and you didn't follow them.
- **Something else:** name it.

An adequate rule needs no change; say so.

Route each fix by cause:

- **Skill defect:** fix it in its publisher now, as `agent:lanes` says if it is separate work, or defer it as a work item in the publisher's tracker.
- **Tool gap:** report it where the tool's owner tracks gaps, through its own reporting tool if it has one, otherwise as a work item in its tracker.
- **Prompt wording:** tell the user in one sentence what the wording invited and a better phrasing, and record it, paraphrased, where the user keeps prompting notes. Where there are none, give the note to the user in your reply and say it wasn't recorded.
- **Agent error:** say so plainly.
- **Something else:** name its owner and tell the user.

Report each cause with its evidence and where its fix went. Work on the instance raised only when the user
asks. Your own work that leaves their request unfinished is the exception: correct it once you have found the
cause. A note in [agent memory](../../conventions/machine-agnostic/SKILL.md) is not a fix: it is at most a
stopgap that names the work item or change replacing it.

```text
Asked for PRs "reviewed by the standards and by the review command", the agent ran the command
and, beside it, the standards' review procedure that the command already runs.
Causes:
- Wording: two reviewers named. Better: "every PR gets the review command".
- Skill defect: "a review you ran yourself".
- Tool gap: the review command could refuse a second review of a reviewed head.
- Agent error: defended it when asked.
```

## Check

Check that each cause has evidence, that a permanent fix went to its owner, that you worked on the instance
only where the user asked or your own work had left their request unfinished, after finding the cause, and that
no memory note counted as the fix and any you wrote names what replaces it.
