# Context node format

A context node is a `CONTEXT.md` in the folder it describes. It routes: it says what the folder is for and where to go next. It never holds content: no architecture essays, no copied code, no restated rules. Point at the files that own the detail.

## Which folders get a node

The project root always does. Below it, a folder gets a node when it is either:

- a **module root**: it holds a build or package file (`build.gradle.kts`, `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `*.csproj` and the like), or
- a **package with its own responsibility**: it holds source files that do one job together.

Skip a folder when it:

- only leads to one other folder, with no files of its own (`src/main/java/com/example/` collapses into one step: the parent's Children row links straight past it);
- holds build output, dependencies or generated code (`build/`, `dist/`, `node_modules/`, `.gradle/`, `target/`, `generated/`);
- holds only resources or assets (`res/`, `assets/`, `static/`, images, fonts);
- mirrors the main source layout for tests (the main package's node covers its tests under Key files);
- is a **small leaf**: no subfolders and three files or fewer. Its parent lists it under Children with its key file inline, instead of linking a node.

## Template

```markdown
---
updated: {short commit sha this node was last checked against}
---

# {folder}: {its job in five words}

{One sentence: the one job this folder does.}

## Children

| Folder | What it's for |
| ------ | ------------- |
| [`{child}/`]({child}/CONTEXT.md) | {one line, written so an agent can match a request to it} |
| `{small-leaf}/` | {one line}. Key file: `{small-leaf}/{file}` |

## Key files

- `{file}`: {one line}

## Depends on / Used by

- Depends on: [{folder}]({relative path}/CONTEXT.md), {why, in a few words}
- Used by: [{folder}]({relative path}/CONTEXT.md)

## Rules

- [{rule name}]({relative path}/.agents/rules/{rule}.md)

## Do NOT load

{What an eager agent would wrongly pull in for work here: a huge generated file, a sibling that looks related but isn't.}

## If you change this

- Hits: {what else breaks or must change}
- Does not hit: {what looks connected but isn't}
```

## Rules for writing one

- **Under 500 tokens.** If it won't fit, it's carrying content that belongs in the files it points to.
- **Children descriptions do the routing.** Write each one so an agent holding a request ("there's an issue in the retro logic") can tell whether to go down that branch. Name what the folder does, in the project's own words (use `.agents/GLOSSARY.md` terms where they exist), not what it's named.
- **Leave out empty sections.** A leaf has no Children; a folder with no notable dependencies has no Depends on. Never write "None".
- **Key files: three to seven.** The ones a newcomer would open first, not an inventory.
- **Links are relative** and must resolve. Rules link into `.agents/rules/`; never restate a rule.
- **The root node** follows the same template. Its Children table lists the top-level folders that qualify, and also points to `.agents/` (rules, procedures, glossary, ADRs), `.docs/README.md` (the index of project documentation) and `.ai/ai-workspace/` (agent output) with one line each.
