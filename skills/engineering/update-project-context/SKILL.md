---
name: update-project-context
description: Build or refresh the project's CONTEXT.md tree, the per-folder notes an agent walks from /CONTEXT.md to find the files relevant to a request. Use after code changes that add, remove, move or reshape folders, when a context node is stale or missing, when the walk failed to find something, or when the user says "update the context".
argument-hint: "Optional: a folder path to rebuild just that subtree"
---

# Update Project Context

Keep the **context tree** true to the code. Every qualifying folder has one `CONTEXT.md` (a **context node**) describing that folder and linking to its children; `/CONTEXT.md` is the root. An agent reaches any folder by reading the root, then following the matching child, a few small reads down.

Node format, and which folders qualify: [CONTEXT-NODE-FORMAT.md](./CONTEXT-NODE-FORMAT.md). Read it before writing any node.

## Pick the mode

- **Build**: no `/CONTEXT.md` exists. Walk the whole tree from the root.
- **Subtree**: the user passed a path. Rebuild every node at or below it, plus its parent's Children row.
- **Refresh** (the default): a tree exists and no path was given. Update only what changed since each node was written.

## Build

1. List the project's folders, skipping what never qualifies (see the format file). Respect `.gitignore`.
2. Decide which folders get a node, bottom-up: leaves first, so each parent can describe its children from their finished nodes.
3. For each node, read the folder's files enough to state its one job, its key files and what it depends on. Read code, not just names: a description that would mislead the walk is worse than none.
4. Write the root last. Its Children table is the first thing every agent reads, so spend the most care there.

On a large project, split step 3 across subagents by top-level folder, each started with a fresh context window and given the format file. Write the parent nodes and the root yourself, from their results.

## Refresh

1. For each node, run `git diff --name-status <updated-sha>..HEAD -- <its folder>`, where `<updated-sha>` is the node's `updated:` frontmatter. Also include uncommitted changes (`git status --porcelain`).
2. Map each changed path to the **nearest `CONTEXT.md` above it**. Those nodes are stale.
3. For each stale node, re-read what changed and rewrite only the sections it affects. A one-line bug fix rarely changes a node; a new file, a moved responsibility or a new dependency usually does. If nothing in the node changed, still bump `updated:`.
4. **New folders** that qualify get a new node, and a row in their parent's Children table.
5. **Deleted folders** lose their node, and the row in their parent.
6. A folder that crossed the qualifying line (grew past a small leaf, or shrank into one) gains or loses its node; move its description into or out of the parent's Children row.

If a node's `updated:` sha isn't in the history (rebased away), treat that node as stale.

## Checks

The run is not done until both pass. Fix and re-check; don't report success with either failing.

1. **Size**: every node is under 500 tokens (about 2,000 characters). A node over the line is carrying content: move detail into the files it points to, or split the folder's description across child nodes.
2. **Walk test**: from `/CONTEXT.md`, every node is reachable through Children links in at most 3 reads, and every link resolves to a file that exists. Where a branch runs deeper, list the deep child directly in a higher node's Children table.

Then report: nodes created, updated and deleted, and any folder you weren't sure how to describe.
