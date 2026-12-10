# AI Assistant Playbook

My personal set of coding-agent skills, forked from [mattpocock/skills](https://github.com/mattpocock/skills) and trimmed to taste.

## Install

With [skills.sh](https://skills.sh):

```bash
npx skills@latest add DinuCatalinLiviu/ai-assistant-playbook            # choose agent and skills interactively
npx skills@latest add DinuCatalinLiviu/ai-assistant-playbook -a claude-code
```

Skills install into the current project by default (tracked in `skills-lock.json`), or for your user with `-g`.

When working on this repo locally, `scripts/link-skills.sh` symlinks every skill into `~/.claude/skills` and `~/.agents/skills` instead, so edits apply immediately.

## Setup

Run `/setup-project` on a fresh project. It shows its plan and asks Y/N, then:

- lays down `.agents/` (the `AGENTS.md` entry file, `rules/`, `procedures/`, `skills/`, and later the glossary and ADRs), `.ai/ai-workspace/` for agent output, and `.docs/` for project documentation (Markdown, UPPER_SNAKE_CASE names);
- turns `CLAUDE.md` and `GEMINI.md` into one-line includes of `.agents/AGENTS.md`;
- asks which issue tracker you use, and your triage labels;
- builds a `CONTEXT.md` tree: one small note per qualifying folder, rooted at `/CONTEXT.md`, that the agent walks to find the files a request needs.

Run `/update-project-context` after changes to keep that tree current.

## Update

Updating a project takes two steps:

1. **Update the skills**:

   ```bash
   npx skills@latest update --discover --prune    # -p for project skills, -g for global
   ```

   `--discover` installs skills added here since your last install; `--prune` removes ones deleted here. Teammates run `npx skills@latest install` to match the committed `skills-lock.json`.

2. **Update the project layout**: run `/setup-project` again. On a project it already set up, it re-renders `.agents/AGENTS.md` from the current template (keeping your own lines and sections), rewrites the `CLAUDE.md` / `GEMINI.md` shims, adds whatever the current layout has that the project lacks, and refreshes the `CONTEXT.md` tree. It shows the full diff and asks Y/N first. Content in `.agents/`, `.ai/` and `.docs/` is never overwritten.

## Reference

These split on one axis: who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Skills I use daily for code work.

**User-invoked**

- **[how-to](./skills/engineering/how-to/SKILL.md)**: Ask which skill or flow fits your situation. A router over the skills in this repo.
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `.agents/GLOSSARY.md` and ADRs inline.
- **[triage](./skills/engineering/triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[setup-project](./skills/engineering/setup-project/SKILL.md)**: Set up a fresh project for agents: the `.agents/`, `.ai/` and `.docs/` layout, issue tracker and triage labels, and the first `CONTEXT.md` tree. Re-run after updating the skills to bring an existing project to the current layout.
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker. No interview, just synthesizes what you've already discussed.
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, written as text in a local file, or as native blocking links on a real tracker.
- **[to-docs](./skills/engineering/to-docs/SKILL.md)**: Turn the conversation, or a topic you name, into developer documentation in `.docs/`, updating an existing doc before creating one and checking every fact against the code.
- **[implement](./skills/engineering/implement/SKILL.md)**: Build the work described by a spec or set of tickets, driving `/tdd` at pre-agreed seams and closing out with `/code-review` before committing.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/code-review`.
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**: Plan a huge chunk of work, more than one agent session can hold, as a shared map of decision tickets on the issue tracker, and resolve them one at a time until the way to the destination is clear.
- **[retro](./skills/engineering/retro/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.

**Model-invoked**

- **[prototype](./skills/engineering/prototype/SKILL.md)**: Build a throwaway prototype to answer a design question, either a single shareable HTML file for state/logic questions, or several radically different UI variations toggleable from one route.
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[research](./skills/engineering/research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in `.ai/ai-workspace/research/`, run as a background agent.
- **[tdd](./skills/engineering/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model: challenge terms against the glossary, stress-test with edge-case scenarios, and update `GLOSSARY.md` and ADRs inline.
- **[update-project-context](./skills/engineering/update-project-context/SKILL.md)**: Build or refresh the project's `CONTEXT.md` tree, the per-folder notes an agent walks from `/CONTEXT.md` to find the files a request needs.
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.
- **[code-review](./skills/engineering/code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents so neither pollutes the other.
- **[pr](./skills/engineering/pr/SKILL.md)**: The shape a pull request body should take: a summary as the smallest visual that makes the change clear, before/after evidence that it works, and a merge-danger call (one-way or two-way door, plus blast radius).
- **[wizard](./skills/engineering/wizard/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.
- **[organize-project-folders](./skills/engineering/organize-project-folders/SKILL.md)**: Group project folders, modules and packages by component cohesion (REP, CCP, CRP) so files that change together live together, and keep the dependency graph acyclic.

### Productivity

General workflow tools, not code-specific.

**User-invoked**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[handoff](./skills/productivity/handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[teach](./skills/productivity/teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can, filled in async, or together over a meeting. It grills you about the send (who it's for, what you need back), not the subject.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain English, using your `GLOSSARY.md` vocabulary.

**Model-invoked**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved. The reusable interview primitive behind `grill-me`, `grill-with-docs`, `triage`, `wayfinder` and `improve-codebase-architecture`.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.
