# Agent standards

Apply these conventions to how a coding agent works in a project, whatever its
language. A project can select them independently of its coding agent.

The `agent` plugin lives in `plugins/agent/`. Each convention lives in full in
the skill that applies it, under `skills/conventions/`, and a procedure that
needs judgement is a task, under `skills/tasks/`. Each skill's `metadata` says
when it loads, in
[TJentic's format](https://github.com/tjentic/tjentic/blob/main/docs/skill-format/README.md):
TJentic gives an agent its text before the step it is about, or from the start
for one marked `always-on`. Without TJentic, Claude Code and Codex load it by its
description.

| Skill | What it covers |
| --- | --- |
| [`agent:solution-assessment`](plugins/agent/skills/conventions/solution-assessment/SKILL.md) | Recommending the option that is better on its merits, and surveying for a maintained library before writing general-purpose code |
| [`agent:machine-agnostic`](plugins/agent/skills/conventions/machine-agnostic/SKILL.md) | Shipping fixes and setup through the repository, never as local tweaks, and where a lasting rule goes, never the user's global instruction files |
| [`agent:project-setup`](plugins/agent/skills/conventions/project-setup/SKILL.md) | Selecting a repository's standards and plugins, and where the selection lives |
| [`agent:instruction-files`](plugins/agent/skills/conventions/instruction-files/SKILL.md) | Pairing `AGENTS.md` and `CLAUDE.md` |
| [`agent:naming`](plugins/agent/skills/conventions/naming/SKILL.md) | Plain names for files, commands, flags, types and variables |
| [`agent:lanes`](plugins/agent/skills/tasks/lanes/SKILL.md) | Task: rating the capability lane of agent work before doing or delegating it, choosing whether it runs in this conversation, a subagent or a new session, and when one goal may be split across agents or pull requests |
| [`agent:mistakes`](plugins/agent/skills/tasks/mistakes/SKILL.md) | Task: finding the root causes of a mistake or failure the user raises and routing a permanent fix |
