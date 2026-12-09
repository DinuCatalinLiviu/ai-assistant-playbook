# AGENTS.md template

Seed for `.agents/AGENTS.md`. Keep the result under about 60 lines: it routes and never holds content. Keep the marker comment on the first line; `setup-project` uses it to tell the project is already set up.

```markdown
<!-- setup-project -->
# {Project name}

{One sentence: what this project is.}

## Find your context

Before acting on a request, read `/CONTEXT.md`. In its Children table, pick the child whose description matches the request and read that child's `CONTEXT.md`. Repeat until a node names the files you need, then read those. Read siblings only when a node's *Depends on* points there; never read the whole tree. If no child matches, search the code, and note the gap so `update-project-context` can fill it.

When your change adds, removes or reshapes a folder, or changes what a folder is for, update its `CONTEXT.md` in the same change.

## Rules

Coding standards live in `.agents/rules/`. Read the ones a context node links to; they apply to every change.

## Procedures

- Issue tracker: `.agents/procedures/issue-tracker.md`
- Triage labels: `.agents/procedures/triage-labels.md`

## Domain docs

- **`.agents/GLOSSARY.md`** is the project's domain language. When your output names a domain concept (an issue title, a test name, a hypothesis), use its term, not a synonym it lists under *Avoid*. In a multi-context project, `.agents/GLOSSARY-MAP.md` points to one glossary per context.
- **`.agents/adr/`** records hard-to-reverse decisions. Read the ones touching the area you work in. If your output contradicts one, say so explicitly rather than silently overriding it.

If these don't exist yet, proceed silently; `domain-modeling` creates them when a term or decision is first resolved.

## Project documentation

`.docs/` holds documentation for developers: Markdown files named in UPPER_SNAKE_CASE (`RELEASE_PROCESS.md`, `TESTING_GUIDE.md`). `.docs/README.md` indexes them, one line each; read it to find a doc. Never put agent material (rules, procedures, glossary, ADRs, agent output) in `.docs/`. The user writes new docs with `/to-docs`.

## Agent workspace

Write what you produce (local issues, research notes, handoffs, rejected-request records) under `.ai/ai-workspace/`, never loose in the repo.
```

Drop the `Triage labels` line when `.agents/procedures/triage-labels.md` wasn't written.
