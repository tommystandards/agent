---
name: lanes
description: Use when starting any work, or a design, review, investigation or other new stage of it, meeting separate work along the way, delegating it to a subagent, another session or a workflow, splitting it across agents or pull requests, or assessing it, to choose its lane, model and effort.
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

- **Separate work, whatever its lane:** anything that comes up while you work on a goal, noticed by you or raised by the user, that the goal doesn't need and that takes its own investigation, change or pull request, such as a defect in another repository or why a mistake happened. Make starting the subagent your first step on it, before looking into it yourself, then carry on with your goal while it runs.
- **Related work** that needs a stronger lane than yours, or a fresh context such as an independent evaluation. It does the work, and you own the diagnosis, decisions and final judgment that rest on it.

This is the user's request for those subagents, so a tool's advice to spawn only when asked or certain doesn't apply to them. Keep the rest of your goal's work that your lane covers, and any question a few commands answer. Use a separate session instead when the user will steer the work themselves or it must outlast yours.

Brief research with the open question and its candidates, your current answer only as one of them. Tell a delegated agent to stop everything it started in the background before it reports done.

Do one goal as one piece, built by one agent in one pull request. Split it across agents or pull requests only when all three hold, and state each answer before splitting: (a) the parts change no file in common, and every interface between them is already merged or written in an accepted design, by name and signature; (b) the machine has a free core and memory for each part's build and tests, and the remaining usage covers each part's full run; (c) the time saved is more than each extra part adds: its own context, build, review loop and relayed interface changes. A dependency table shows order, not independence. Stacking removes waiting, not review. A part with its own work item is still part of the goal. Separate work, as above, is not a part, so these tests don't apply to it. Changes in separate repositories, and steps that must be merged or released before the next can start, are separate pull requests, and handing later steps to another lane is a handoff, not a split.

If a cheaper lane you delegate to is unavailable, continue with the current one and say so. If a needed lane stronger than the current one is unavailable, say so and ask the user how to proceed, rather than carry on with a weaker model or effort.
