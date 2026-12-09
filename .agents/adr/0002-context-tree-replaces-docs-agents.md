# A per-folder CONTEXT.md tree replaces docs/agents/ and docs/adr/

`setup-project` builds a **Context tree** for the project: a `CONTEXT.md` in every qualifying folder, rooted at `/CONTEXT.md`, which `.agents/AGENTS.md` links to with a walk rule. Skill config moves to `.agents/procedures/`, agent output to `.ai/ai-workspace/`, and the glossary and ADRs to `.docs/`. This follows ICM's core invariant ("every working folder has a contract") so an agent reaches the relevant folder in about three small reads (roughly 1,500 tokens) instead of preloading project-wide docs.

## Considered Options

- **StarTaxi's tier system** (always-loaded `project-structure.md`, `project-integration.md` and a keyword registry, plus `CONTEXT.md` per module and screen): rejected, because Tier 1 alone costs about 44k tokens on every task and the registry routes by keyword matching.
- **A separate map folder mirroring the code** (`.ai/ai-context/map/...`): rejected, because it needs path-translation rules and drifts on every rename, while a co-located node moves with its folder.
- **ICM's System map cards** (object and process cards with `path:line` citations): deferred, because every citation must be re-verified on each code change; folder nodes answer "where is X" at a fraction of the upkeep.
