---
name: to-docs
description: "Turn the current conversation, or a topic you name, into project documentation for developers in .docs/: updating an existing doc before creating a new one, every fact checked against the code."
argument-hint: "Optional: the topic to document, e.g. \"release process\""
disable-model-invocation: true
---

# To Docs

Write documentation for the project's **developers** into `.docs/`. A developer doc explains how to do something in this project and why it works that way: setting up locally, releasing, running the test framework, how a subsystem fits together. Agent material (rules, procedures, glossary, ADRs, context nodes) belongs in `.agents/` or the context tree, never here.

Work from the current conversation. If the user passed a topic, document that topic, using the conversation as a source where it helps.

## 1. Find the doc's home

Read `.docs/README.md`, the index of every doc. If it doesn't exist, list `.docs/`.

- If a doc already covers the topic, **update it**: extend or correct the sections that changed, and leave the rest alone. One topic has one doc.
- If the topic belongs inside an existing doc's scope, add a section there rather than a new file.
- Only when no existing doc fits, create a new one.

Tell the user which it is (update, new section, or new file, with the path) before writing.

## 2. Gather and verify

Collect the facts from the conversation and the code. Then check each one in the repo before it goes in the doc: every command runs as written, every path exists, every config key and default value matches the source. A wrong doc costs more than a missing one, because developers trust it. If you can't verify a fact, say so in the doc ("unverified: …") or leave it out, and tell the user.

Don't copy what lives elsewhere. Link to it:

- a decision and its reasoning: the ADR in `.agents/adr/`
- what a folder is for: its `CONTEXT.md`
- exact behaviour: the source file, by path
- another topic: the other doc in `.docs/`

## 3. Write

New file name: the topic in UPPER_SNAKE_CASE, `.md` extension: `.docs/RELEASE_PROCESS.md`, `.docs/LOCAL_SETUP.md`. Name it the way a developer would look for it.

Every doc follows this frame:

```markdown
# {Topic, in plain words}

{One paragraph: what this doc covers and the single most important thing to know.}

## When you need this

{The situations that bring a developer here, as a short list.}

## {Body sections}

{Whatever shape the topic needs: numbered steps for a procedure, explanation for how something works, tables for reference values. Use the project's terms from `.agents/GLOSSARY.md` where they exist.}

## See also

- {Links to related docs, ADRs, CONTEXT.md nodes and source files.}
```

Keep it as short as the topic allows. Write for a developer new to this part of the project: name the prerequisite, then the step; explain a term the first time it appears or link to where it's defined.

## 4. Update the index

`.docs/README.md` lists every doc in `.docs/`, one line each: the linked file name and what a developer finds there. Create it if missing (title `# Project documentation`), add the new doc, or fix the line of a doc whose scope changed. Keep the list alphabetical.

## 5. Report

Give the user the path, whether it was created or updated, and any fact you couldn't verify.
