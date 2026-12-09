# Matt Pocock Skills

A collection of agent skills (slash commands and behaviors) loaded by Claude Code. Skills are organized into buckets and consumed by per-repo configuration emitted by `/setup-project`.

## Language

**Issue tracker**:
The tool that hosts a repo's issues: GitHub Issues, Linear, local markdown files in the **Agent workspace**, or similar. Skills like `to-tickets`, `to-spec`, and `triage` read from and write to it.
_Avoid_: backlog manager, backlog backend, issue host

**Issue**:
A single tracked unit of work inside an **Issue tracker**: a bug, task, spec, or slice produced by `to-tickets`.
_Avoid_: ticket (use only when quoting external systems that call them tickets, or for a **Decision ticket**, see below)

**Decision ticket**:
A `wayfinder` unit: a child **Issue** of a `wayfinder:map` holding a *question* whose resolution is a decision, not a slice of a build to execute. The **decision** qualifier is what keeps it distinct from an implementation ticket; `wayfinder` introduces the term, then uses "ticket".

**Triage role**:
A canonical state-machine label applied to an **Issue** during triage (e.g. `needs-triage`, `ready-for-afk`). Each role maps to a real label string in the **Issue tracker** via `.agents/procedures/triage-labels.md`.

**Context tree**:
The set of **Context nodes** in a project, rooted at `/CONTEXT.md`, that an agent walks to find the files relevant to a request.
_Avoid_: context map, tier docs, context registry

**Context node**:
One `CONTEXT.md`, describing the folder it sits in and listing that folder's children with one line each.
_Avoid_: context doc, module doc, contract

**Walk rule**:
The instruction in `.agents/AGENTS.md` for going from the root of the **Context tree** down to the relevant **Context node**, one matching child at a time.
_Avoid_: context loading, routing protocol

**Agent workspace**:
The `.ai/ai-workspace/` folder, where agents write what they produce: local **Issues**, research, handoffs, rejected requests.
_Avoid_: scratch, scratchpad

**Project docs**:
The `.docs/` folder: documentation written for the project's developers, as Markdown files named in UPPER_SNAKE_CASE. Never holds agent material such as rules, procedures, the glossary or ADRs.
_Avoid_: developer docs folder, docs/

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time
- A **Decision ticket** is an **Issue** (a child of a `wayfinder:map`)
- A **Context tree** holds many **Context nodes**, one per qualifying folder
- A local **Issue tracker** keeps its **Issues** in the **Agent workspace**

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it. Resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager". Resolved: collapsed into **Issue tracker**.
