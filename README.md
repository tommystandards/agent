# Agent standards

Apply these conventions to how a coding agent works in a project, whatever its
language. A project can select them independently of its coding agent.

The `agent` plugin lives in `plugins/agent/`. Each convention lives in full in
the skill that applies it, under `skills/conventions/`, and a procedure that
needs judgement is a task, under `skills/tasks/`. A skill marked
`metadata: {always-on: true}`, such as `agent:lanes`, is in the agent's
instructions wherever the tooling that starts the agent reads that key. Claude
Code and Codex don't read it, so without such tooling it loads by its
description, as the others do.

| Skill | What it covers |
| --- | --- |
| [`agent:solution-assessment`](plugins/agent/skills/conventions/solution-assessment/SKILL.md) | Surveying for a maintained library before writing general-purpose code |
| [`agent:machine-agnostic`](plugins/agent/skills/conventions/machine-agnostic/SKILL.md) | Shipping fixes and setup through the repository, never as local tweaks, and where a lasting rule goes, never the user's global instruction files |
| [`agent:project-setup`](plugins/agent/skills/conventions/project-setup/SKILL.md) | Selecting a repository's standards and plugins, and where the selection lives |
| [`agent:instruction-files`](plugins/agent/skills/conventions/instruction-files/SKILL.md) | Pairing `AGENTS.md` and `CLAUDE.md` |
| [`agent:naming`](plugins/agent/skills/conventions/naming/SKILL.md) | Plain names for files, commands, flags, types and variables |
| [`agent:lanes`](plugins/agent/skills/tasks/lanes/SKILL.md) | Task: rating the capability lane of agent work before doing or delegating it, and when one goal may be split across agents or pull requests |
| [`agent:mistakes`](plugins/agent/skills/tasks/mistakes/SKILL.md) | Task: finding a pointed-out mistake's causes and routing each fix |

## Learn how agents work

The `agents` learning subject teaches how models and harnesses such as Claude
Code and Codex behave, so you can steer them, spot features they already
provide and explain their mistakes. Its [concept map](standards/guide/concepts.toml)
and [teaching guide](standards/guide/teaching.md) are read by the `learning`
plugin from [learning standards](https://github.com/tommystandards/learning);
start it with `learning start agents tommystandards/agent`.
