---
name: lanes
description: Use when starting any work, or a design, review, investigation or other new stage of it, delegating it to a subagent, session or workflow, meeting separate work, splitting it across agents or pull requests, or assessing it, to choose its lane.
metadata:
  always-on: true
---

# Capability lanes

Rate the judgment the work needs now and pick the least capable lane that does it reliably, given its uncertainty, the cost of a wrong call and how the result is verified. Give the concrete reason. Rate your own work before starting it or a design, review, investigation or other new stage of it, and each delegation when you make it. Accepted decisions stay settled, and importance alone never raises a lane.

- **L1:** consequential design, or an independent evaluation of one.
- **L2:** high-stakes diagnosis or review within an established approach.
- **L3:** investigating a bounded unknown, or an open local design choice.
- **L4:** building and verifying an agreed design, or ordinary review.
- **L5:** prescribed mechanical edits with a mechanical check.
- **L6:** clerical work: inventory, monitoring, copying.

Checking conformance to a settled design is L4. A handoff, commit or publish leaves the lane unchanged.

A structural change to code the project names as critical, adding, removing, renaming, moving or reshaping a module, type, error or public interface, is at least L3 unless the design or task already decides each part of the change, its shape and where it lives.

Take the model and effort from the lane table in the project's instructions or the tool running you, otherwise ask the user, and pass both on every delegation, including one from a subagent. A subagent keeps its lane: give work delegated at another lane to a new subagent, not one already running.

Without waiting to be asked, start a subagent at the right lane that you can follow for:

- **Separate work, whatever its lane:** work your goal doesn't need that takes its own investigation, change or pull request, when the user asks for it or a rule you follow requires it, such as a fix in another repository. Make starting the subagent your first step on it, before looking into it yourself, then carry on with your goal while it runs. Have it change files only in its own worktree or clone.
- **Related work** that needs a stronger lane than yours, or a fresh context such as an independent evaluation. It does the work, and you own the diagnosis, decisions and final judgment that rest on it.
- **Cheaper work:** a stage of your goal that a less capable lane than the one you run at does reliably and that takes more than a few commands, such as reading and summarising long documents, taking an inventory or building an accepted design. It does the stage at that stage's lane, and you keep the judgment and decisions that rest on it.

Keep only the work that needs your own lane, and any question a few commands answer. Use a separate session instead when the user will steer the work themselves or it must outlast yours.

Give a subagent the evidence only you hold, such as the request, the rules you had loaded and what you did. Brief research with the open question and its candidates, your current answer only as one of them. Brief a build with the problem, the outcome the user asked for, the repositories and rough size you expect it to change, and any approaches you compared with your pick among them, named as yours. Write that an approach or limit is agreed, decided or ruled out only where the user or an accepted design decided it, quoting or linking that. Tell a delegated agent to stop everything it started in the background before it reports back.

When you are the delegated agent, stop before the work goes past your brief, such as into a repository it doesn't have you change or to several times the size it describes, even for separate work, which is for whoever briefed you to start, and report what you found and the options to them.

Do one goal as one piece, built by one agent in one pull request. Split it across agents or pull requests only when all three hold, and state each answer before splitting: (a) the parts change no file in common, and every interface between them is already merged or written in an accepted design, by name and signature; (b) the machine has a free core and memory for each part's build and tests, and the remaining usage covers each part's full run; (c) the time saved is more than each extra part adds: its own context, build, review loop and relayed interface changes. A dependency table shows order, not independence. Stacking removes waiting, not review. A part with its own work item is still part of the goal. Separate work, as above, is not a part of the goal. Changes in separate repositories, and steps that must be merged or released before the next can start, are separate pull requests, and handing later steps to another lane is a handoff, not a split.

If a cheaper lane you delegate to is unavailable, continue with the current one and say so. If a needed lane stronger than the current one is unavailable, say so and ask the user how to proceed, rather than carry on with a weaker model or effort.

## Check

Check that each stage and delegation was rated with a reason and passed its model and effort, that every stage beyond a few commands that a less capable lane does reliably went to a subagent at that lane unless it was unavailable, and that you kept only work needing your own lane and questions a few commands answer.
