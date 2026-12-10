---
name: setup-project
description: "Set up a project for coding agents: the .agents/, .ai/ and .docs/ layout, the issue tracker and triage labels, and an initial CONTEXT.md tree the agent walks to find context. Re-run after updating the skills to bring an existing project to the current layout."
disable-model-invocation: true
---

# Setup Project

Lay down the agent infrastructure a project needs:

```
CLAUDE.md, GEMINI.md          one-line shims: @.agents/AGENTS.md
CONTEXT.md                    root of the context tree
<qualifying folder>/CONTEXT.md
.agents/
  AGENTS.md                   identity, walk rule, pointers (the entry file)
  rules/                      coding standards the code must follow
  procedures/                 how to do things here: issue-tracker.md, triage-labels.md
  skills/                     project-local skills
  GLOSSARY.md, adr/           domain language and decisions (created lazily)
.claude/skills                symlink to ../.agents/skills
.ai/ai-workspace/             what agents produce: issues/, out-of-scope/, research/, handoffs/
.docs/                        project documentation for developers (UPPER_SNAKE_CASE.md), indexed in README.md
```

This is a prompt-driven skill, not a deterministic script. Explore, show the plan, get a yes, then write.

## 1. Check whether this project is ours already

If `.agents/AGENTS.md` contains the line `<!-- setup-project -->`, the project is already set up: skip steps 2 to 7 and follow [Re-run](#re-run) instead.

## 2. Explore

Read what exists; don't assume:

- `git remote -v`: GitHub, GitLab, other, or none?
- Entry files: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` at the root. Note which are non-empty.
- Other agent frameworks: `.cursor/rules`, `.cursorrules`, `.github/copilot-instructions.md`, `.windsurfrules`, `.claude/skills`, an existing `.agents/` or `.ai/`.
- Any `CONTEXT.md` anywhere in the tree (skip `build/`, `node_modules/`, `.git/` and similar).
- Domain docs elsewhere: `GLOSSARY.md`, `CONTEXT-MAP.md`, `docs/adr/`.
- Is the `triage` skill installed? (a `triage` folder beside this one, or `triage` among your available skills.) This decides whether step 4's label question runs.

If any `CONTEXT.md` already exists, **stop**: tell the user this skill can't safely merge someone else's context tree, and list the files it found.

## 3. Show the plan and ask Y/N

Present, in this order:

1. **What it will create**: the tree above, with the entry files it will turn into shims.
2. **What it found**, each with what happens to it:
   - A non-empty `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`: its content moves into `.agents/AGENTS.md` under a `## Carried over` heading, then the file becomes a one-line shim.
   - Other frameworks' files (`.cursor/rules`, `.github/copilot-instructions.md`, an existing `.agents/skills/`, and so on): left untouched, listed as **not migrated**.
   - Existing `GLOSSARY.md` or `docs/adr/`: offered to `git mv` into `.agents/` (ask separately in step 4).
3. **Nothing is overwritten and nothing is deleted.**

Then ask: **Continue? (Y/N)**. On anything but a clear yes, stop without writing.

## 4. Ask the configuration questions

One question, one answer, then the next. Lead each with the recommended answer so the user can accept it in a word.

**Issue tracker.** Where issues for this project live. Skills like `to-tickets`, `triage` and `to-spec` read from and write to it.

- If a `git remote` points at GitHub, propose **GitHub** (`gh` CLI); at GitLab, propose **GitLab** (`glab` CLI).
- Otherwise offer **Local markdown** (issues as files under `.ai/ai-workspace/issues/`), or **Other** (Jira, Linear and so on: ask for a one-paragraph description of the workflow and record it as prose).

A GitHub or GitLab tracker needs a reachable repo. When no `git remote` points at the chosen host, get the repo URL and wire it up (`git init` if needed, `git remote add origin <url>`). Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and say what's missing.

**Triage labels.** Skip if `triage` isn't installed. Otherwise ask exactly one question: *Keep the default triage labels? (recommended: yes)*. The defaults are the five canonical roles, each label equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Only on **no**, collect the overrides.

**Existing domain docs.** Only if step 2 found a `GLOSSARY.md` or `docs/adr/` outside `.agents/`: offer to `git mv` them to `.agents/GLOSSARY.md` and `.agents/adr/`.

## 5. Write

1. **`.agents/AGENTS.md`** from [AGENTS-TEMPLATE.md](./AGENTS-TEMPLATE.md). Fill the identity line from the README or the build files. Append any carried-over entry-file content under `## Carried over`.
2. **Shims.** `CLAUDE.md` holds exactly `@.agents/AGENTS.md`. `GEMINI.md` holds `@.agents/AGENTS.md`. Write a root `AGENTS.md` shim reading `Read .agents/AGENTS.md first.` only if the user uses an agent that reads a root `AGENTS.md` (Codex, Cursor and others); ask if unsure.
3. **`.agents/procedures/issue-tracker.md`** from the matching seed: [issue-tracker-github.md](./issue-tracker-github.md), [issue-tracker-gitlab.md](./issue-tracker-gitlab.md) or [issue-tracker-local.md](./issue-tracker-local.md). For "other", write it from the user's description. The GitHub and GitLab seeds carry a "PRs as a request surface" flag, defaulted **off**; leave it off.
4. **`.agents/procedures/triage-labels.md`** from [triage-labels.md](./triage-labels.md), only when the label question ran. On GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).
5. **Empty folders** that later skills write into: `.agents/rules/`, `.agents/skills/`, `.ai/ai-workspace/`. Put a `.gitkeep` in each so git keeps them. Create `.docs/README.md` holding only the heading `# Project documentation`: it is the index `/to-docs` keeps current. Don't create the `ai-workspace` subfolders, `.agents/GLOSSARY.md` or `.agents/adr/`; the skills that use them create them on first write.
6. **`.claude/skills`** as a symlink to `../.agents/skills`, unless `.claude/skills` already exists (then leave it and say so).

## 6. Build the context tree

Call the Skill tool with "update-project-context" to build the initial `CONTEXT.md` tree from the root. It decides which folders get a node, writes each one, and runs its own checks.

## 7. Done

Show the user the root `CONTEXT.md` and a count of the nodes written. Tell them:

- `/update-project-context` refreshes the tree after code changes.
- `.agents/procedures/*.md` and `.agents/rules/` are theirs to edit directly.
- After updating the skills, running this skill again brings the project to the new layout.

## Re-run

Bring a project this skill already set up to the current layout. `.agents/`, `.ai/` and `.docs/` hold the project's history: keep their content, and only add what the current layout has and they lack. Setup's own scaffolding (the shims, the symlink and the entry file) is rewritten to the current state.

1. **Re-render `.agents/AGENTS.md`.** Build a fresh copy from [AGENTS-TEMPLATE.md](./AGENTS-TEMPLATE.md), then carry over the project's own content from the existing file: the identity line, anything under `## Carried over`, every section the template lacks (in its old position), and every line the project added inside a template section. Template wording replaces old wording of template sections. Done when each line of the old file is either in the new one or is template text the new template replaced.
2. **Collect the other changes**, comparing the project with the tree at the top of this file:
   - **Shims**: `CLAUDE.md` and `GEMINI.md` that aren't exactly `@.agents/AGENTS.md`, and a root `AGENTS.md` (when present) that isn't `Read .agents/AGENTS.md first.` Content added to them since setup moves into `.agents/AGENTS.md` under `## Carried over`.
   - **Missing pieces**: any folder from step 5 that doesn't exist, `.docs/README.md` (then listing each Markdown file already in `.docs/`, one line each), and `.claude/skills` (leave it if it exists as anything else, and say so).
   - **Missing procedures**: when `.agents/procedures/issue-tracker.md` or `triage-labels.md` is absent, ask that question from step 4.
3. **Show the plan and ask Y/N**: the full diff of `.agents/AGENTS.md`, then each shim rewrite and each addition. If nothing differs, say the project is current and skip to step 5. On anything but a clear yes, stop without writing.
4. **Write** the changes.
5. **Refresh the context tree**: call the Skill tool with "update-project-context". Then report what changed.
