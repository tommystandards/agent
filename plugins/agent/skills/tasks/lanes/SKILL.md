---
name: lanes
description: Use when starting any work, or a design, review, investigation or other stage of it, delegating it to a subagent, session or workflow, meeting separate work, splitting it across agents or pull requests, or assessing it, to choose its lane and place.
metadata:
  covers-commands: ["tj lane", "tj handoff", "tj fork"]
  covers-moments: [plan, review]
  loads-on: {run: "tj handoff \"Fix exports\" --title exports"}
  not-on: {run: tj item list}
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

Where the tool running the agent sets the model and effort from the lane, give it only the lane. Otherwise take both from the lane table in the project's instructions or that tool, or ask the user, and pass them on every delegation, including one from a subagent. A subagent keeps its lane: give work delegated at another lane to a new subagent, not one already running.

Without waiting to be asked, run each piece of work in the first of these that fits:

- **A new session:** separate work with its own back-and-forth with the user, or work that must outlast yours.
- **A subagent you can follow:** other separate work, work that needs a fresh context, such as an independent evaluation, and a self-contained part of your goal, other than its build, that takes more than a few commands, such as summarising long documents or taking an inventory. You keep the decisions and final judgment that rest on it.
- **This conversation:** the rest of your goal, above all its main build, which needs what was said while designing it. For work at a stronger lane, or more than a few commands at a cheaper one, move the conversation to that lane, or give the work to a subagent where the tool running you can't.

Separate work is work your goal doesn't need that takes its own investigation, change or pull request, when the user asks for it or a rule you follow requires it, such as a fix in another repository. Start its subagent or session before looking into it yourself, then carry on with your goal. Have it change files only in its own worktree or clone.

Start a subagent or session as a copy of this conversation only when its task needs what was said here and a prompt would lose it, never for an independent evaluation or review.

Give one that isn't a copy the evidence only you hold, such as the request, the rules you had loaded and what you did. Brief research with the open question and its candidates, your current answer only as one of them. Brief a build with the problem, the outcome the user asked for, the repositories and rough size you expect it to change, and any approaches you compared with your pick among them, named as yours. Write that an approach or limit is agreed, decided or ruled out only where the user or an accepted design decided it, quoting or linking that. Tell a delegated agent to stop everything it started in the background before it reports back.

When you are the delegated agent, stop before the work goes past your brief, such as into a repository it doesn't have you change or to several times the size it describes, even for separate work, which is for whoever briefed you to start, and report what you found and the options to them.

Do one goal as one piece, built by one agent in one pull request. Split it across agents or pull requests only when all three hold, and state each answer before splitting: (a) the parts change no file in common, and every interface between them is already merged or written in an accepted design, by name and signature; (b) the machine has a free core and memory for each part's build and tests, and the remaining usage covers each part's full run; (c) the time saved is more than each extra part adds: its own context, build, review loop and relayed interface changes. A dependency table shows order, not independence. Stacking removes waiting, not review. A part with its own work item is still part of the goal. Separate work, as above, is not a part of the goal. Changes in separate repositories, and steps that must be merged or released before the next can start, are separate pull requests, and handing later steps to another lane is a handoff, not a split.

If a cheaper lane you delegate to is unavailable, continue with the current one and say so. If a needed lane stronger than the current one is unavailable, say so and ask the user how to proceed, rather than carry on with a weaker model or effort.

## Check

Check that each stage and delegation was rated with a reason; that work at a stronger lane ran there, or the user was asked how to proceed; that work beyond a few commands at a cheaper lane ran there, unless you said it was unavailable; that the main build stayed in this conversation where it could move to the build's lane; that separate work, fresh-context work and self-contained parts other than the build, beyond a few commands, went to a subagent or new session as above, no independent evaluation or review as a copy; and that each delegation passed its model and effort where the tool running the agent doesn't set them.
