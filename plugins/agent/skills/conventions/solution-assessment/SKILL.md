---
name: solution-assessment
description: Use when recommending or choosing between options, such as names, designs, libraries, keeping what exists or other alternatives, or planning, starting or reviewing general-purpose code, such as a helper, parser, typed ID, algorithm or reusable tool.
metadata:
  covers-commands: ["cargo add", "uv add", "poetry add", "pnpm add", "yarn add", "dotnet add"]
  covers-moments: [plan]
  loads-on: {create: src/retry.rs}
  not-on: {run: git status}
---

# Solution assessment

Owns how options are compared and recommended, and choosing between existing code, a maintained library or tool, and writing it yourself.

- Recommend the option that is better on its merits and say why; what the project or its siblings use today is only a cost of changing, stated as a cost, never a reason an option is better. Code you edit still follows its codebase's existing style.
- Before writing general-purpose code, anything another project would need unchanged, such as a type or wrapper, a parser or conversion, an algorithm, or a reusable tool or service, survey the repository's existing capabilities, then the language's registry and established tools, and use a maintained library that does the job. Write it yourself only when none does it the way the project needs, and say so in the change.
- Count reinvented code as the cost to minimise: a library's added dependency, or a merely adequate standard-library alternative, is no reason to reject it.
- Prefer an actively maintained candidate, with a recent release and recent commits, and among those the one most depended on. Check the registry and repository rather than memory, mark each fact as observed, read in source or only documented, and name the candidates in the change description.
- Where a convention's hand-written example conflicts, use the library and propose correcting the convention. In review, report hand-written general-purpose code that a maintained library provides, naming the library.
- A language's standards add its registry and how to declare and consume a package. Declare an adopted library in the project's manifest and lockfile; a tool the machine needs arrives through the installer, as [machine-agnostic](../machine-agnostic/SKILL.md) says.
- Treat a design the user prescribed as decided, and an agent's unaccepted proposal as only an input. Routine edits and application business logic need no survey.
- Solve deterministic work with deterministic code: a script, fixture or dummy process.

```text
Four of five services call their date-formatting folder `misc`, and one `dates`.
Recommend: `dates` in all five, because it says what the folder holds. Cost: renaming four folders and their imports.

Need: a typed UUID for each entity.
Survey: crates.io lists newtype-uuid, maintained and widely depended on.
Change: use newtype-uuid and name what was compared, instead of a hand-written Id<T>.

Test the session-close watcher against `python -c "import time; time.sleep(600)"`, instead of a Claude session.
```

## Check

Check that each recommendation rests on what makes the option better, with what is used today given only as a cost of changing, and that general-purpose code or a reusable tool follows a survey that names the candidates compared.
