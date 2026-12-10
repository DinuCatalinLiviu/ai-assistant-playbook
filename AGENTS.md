Skills are organized into two bucket folders under `skills/`:

- `engineering/`: daily code work
- `productivity/`: daily non-code workflow tools

Skills install with `npx skills@latest add DinuCatalinLiviu/ai-assistant-playbook`, which picks up every `SKILL.md` in the repo. There is no plugin manifest and no release process: pushing to `main` is the release.

Every skill is listed in the top-level `README.md` and in its bucket's `README.md`, with a one-line description and the skill name linked to its `SKILL.md`. Both group entries into **User-invoked** and **Model-invoked**.

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true` plus `policy.allow_implicit_invocation: false` in `agents/openai.yaml`, reachable only by the human) or model-invoked (model- or user-reachable). See [.agents/invocation.md](./.agents/invocation.md).

[`how-to`](./skills/engineering/how-to/SKILL.md) is the router that maps every user-reachable skill and how they relate. Whenever you add, rename, remove, or change how a user-reachable skill fits the flows, update it so the map stays accurate.

`npm run check-frontmatter` verifies every `SKILL.md` frontmatter parses the way the `skills` installer parses it. CI runs it on every push.

To (re)link every skill into the local harness skill directories (`~/.claude/skills`, `~/.agents/skills`), run `scripts/link-skills.sh`. Each entry is a symlink into this repo, so edits apply immediately; re-run the script after adding, removing, or renaming a skill.

No em-dashes anywhere in this repo's prose. Where a sentence reaches for one, rewrite it with a comma, colon, period, parentheses, or a conjunction, whichever the sentence actually wants; never do a blind character substitution.

Every skill that dispatches a subagent says to start it with a fresh context window. Some harnesses (Codex, for one) fork the parent conversation by default, and a fork inherits the parent's context, which is what the subagent was meant to escape.
