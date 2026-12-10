---
name: organize-project-folders
description: Use when creating, adding to, or reorganizing project folders, modules, packages or files, to group code by component cohesion (REP, CCP, CRP) and keep dependencies acyclic.
---

# Organize project folders by component cohesion

Rule of thumb: **files that change together, deploy together, and belong to the same component live together.** Folders are components, not file-type buckets.

## The principles you must apply

### REP: Reuse/Release Equivalence
*The granule of reuse is the granule of release.*
- Everything in a component (folder/package/module) must share one theme or purpose and make sense under one version number and one changelog.
- Test: "Would a release note for this folder read as one coherent story?" If not, it is a hodgepodge; split it.

### CCP: Common Closure (SRP for components)
*Gather things that change for the same reasons and at the same times. Separate things that change at different times or for different reasons.*
- A component should have one reason to change. A typical requirement change should touch as few components as possible, ideally one.
- Prefer feature/domain folders (`billing/`, `auth/`) over layer/type folders (`controllers/`, `models/`, `utils/`) when a feature change would otherwise ripple across many folders.
- Close components strategically against the kinds of change you expect or have seen (OCP sense of closure).

### CRP: Common Reuse (ISP for components)
*Don't force users of a component to depend on things they don't need.*
- Put together only things that are reused together and are tightly bound (e.g. a container and its iterators).
- If a consumer would use only part of a component, the rest must move out: depending on one class means depending on, and redeploying with, all of it.
- No grab-bag `common/`, `shared/`, `helpers/` folders. Every shared module must be inseparable in use.

### ADP: Acyclic Dependencies
*Allow no cycles in the component dependency graph.*
- Components must form a DAG. Before adding an import across folders, check it doesn't create a cycle.
- Break a cycle by extracting the shared part into a new component both depend on, or by inverting the dependency with an interface owned by the depending side.
- Components should be releasable units others can adopt on their own schedule.

## The tension, and how to choose
REP and CCP are inclusive (bigger components); CRP is exclusive (smaller ones).
- Ignoring CCP: simple changes hit too many components.
- Ignoring CRP: too many unneeded releases/redeploys.
- Ignoring REP: components are hard to reuse.

Default by maturity: **early or application code favors CCP** (develop-ability over reuse). As code gets consumed by other projects or teams, shift toward REP and CRP. Structure is expected to evolve; say so when you restructure.

## Procedure when adding or placing files
1. Name the component the new file belongs to and its single reason to change.
2. List files that will change with it for the same feature/requirement. Co-locate them (code, tests, types, config, styles, migrations specific to it).
3. Check CRP: would any consumer need only part of this folder? If yes, split.
4. Check REP: does the folder still have one theme that would release as a unit?
5. Check ADP: map new cross-component imports; reject cycles.
6. Only create a new top-level component when the reason to change genuinely differs; don't fragment prematurely.

## When reviewing or reorganizing an existing structure
Flag and propose fixes for:
- A single feature change requiring edits across many folders (CCP violation).
- Catch-all folders or packages imported for one item (CRP violation).
- Folders with no coherent theme (REP violation).
- Import cycles between folders (ADP violation).
State which principle each finding violates and the trade-off of the fix. Move files in small steps and keep the build and tests passing.

## Output expectations
When you propose or create a structure, show the tree and one line per component: its purpose and reason to change, plus the dependency direction between components.

## Refresh the context tree
If you created, moved, split, merged or deleted folders, and the project has a `/CONTEXT.md`, call the Skill tool with "update-project-context" once the moves are done and the build passes. It rewrites only the nodes your changes made stale. Skip this when you only placed files into existing folders, or when there is no `/CONTEXT.md` (building a tree from scratch is `/setup-project`'s call, not this skill's).
