---
name: mistakes
description: Use when handling a mistake, defect or failure the user points out, or their asking why something went wrong or was not done, such as "you broke it", "why did nobody work on this" or other complaints, to find root causes and route a permanent fix.
metadata:
  always-on: true
---

# Mistakes

Answer a mistake, defect or failure the user raises with its root causes and, for each one a change can
prevent, a permanent fix routed to its owner, or the owner named where you may not write. There can be several causes: find each, with evidence, before fixing.

- **Skill defect:** a loaded rule, read as written, led to it. Quote it.
- **Tool gap:** the tool running you could have prevented it.
- **Prompt wording:** the request invited the reading you took.
- **Agent error:** the rules and the prompt were clear, and you didn't follow them.
- **Something else:** name it.

An adequate rule needs no change; say so.

Route each fix by cause. Whatever the cause:

- Post or push nothing where neither the user nor their organization maintains, this project included, unless the user asks. Until then, name its owner to the user.
- Write no secret or personal data anywhere, and nothing about a private project where the destination's readers couldn't already see it, even in another repository the user owns. This covers the evidence too.
- Put a security weakness only in a private tracker, or in your reply when there is none.

By cause:

- **Skill defect:** fix it in its publisher now, as `agent:lanes` says if it is separate work, or defer it as a work item in the publisher's tracker.
- **Tool gap:** report it where the tool's owner tracks gaps, through its own reporting tool if it has one, otherwise as a work item in its tracker.
- **Prompt wording:** tell the user in one sentence what the wording invited and a better phrasing, and record it, paraphrased, where the user keeps prompting notes. Where there are none, give the note to the user in your reply and say it wasn't recorded.
- **Agent error:** say so plainly. If a tool could have stopped it, route that as a tool gap too; otherwise there is nothing more to fix.
- **Something else:** fix it where this project or the user owns it.

Once you have found the causes, fix them rather than only the instance the user raised:

- **The cause is in the thing that failed**, such as a bug in the code: fix it, and repair what it already left wrong, such as the files it generated. Until the fix lands, tell the user the instance is still broken.
- **The cause is elsewhere**, such as a tool that let an item go unnoticed: fix or route that, and leave the instance alone unless you caused it or the user asks for it.
- **You did it:** also correct your work and undo any damage it caused, asking before you edit or delete anything already published.

A note in [agent memory](../../conventions/machine-agnostic/SKILL.md) is not a fix: it is at most a stopgap that
names the work item or change replacing it. Report each cause with its evidence and where its fix went.

```text
Asked for PRs "reviewed by the standards and by the review command", the agent ran the command
and, beside it, the standards' review procedure that the command already runs.
Causes:
- Wording: two reviewers named. Better: "every PR gets the review command". Added to the prompting notes.
- Skill defect: "a review you ran yourself". Reworded in its publisher.
- Tool gap: the review command could refuse a second review of a reviewed head. Filed in its tracker.
- Agent error: defended it when asked.
```

## Check

Check each of these:

- Each cause has evidence, and each one a change can prevent has a permanent fix with its owner, its outside owner named to the user, or a reply that says why it has neither.
- A symptom wasn't patched in place of its cause, and what the cause left wrong was repaired.
- The user knows of an instance still broken, and one whose cause lay elsewhere was left alone unless you caused it or the user asked.
- Nothing was posted or pushed where neither the user nor their organization maintains unless the user asked.
- No secret or personal data was written, nothing private went where its readers couldn't already see it, and no security weakness went anywhere public.
- Your own mistaken work and its damage were corrected.
- No memory note counted as the fix, and any you wrote names what replaces it.
