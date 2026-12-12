# Documentation Rules

Rules that an agent **must** obey when it writes or changes documentation in this repository.

## Steps

1. **Read the source.** Read the playbooks, roles, inventory and ADRs that the text describes. This step is complete when you can name the file behind each claim.
2. **Find the home.** Find the one home of each fact in [Homes](#homes). If another file already holds the fact, link to that file. This step is complete when each fact is in one file only.
3. **Write.** Obey [Values](#values), [Terms](#terms), [Style](#style) and [Commands](#commands).
4. **Check.** This step is complete when all of these are true:
   - Each claim matches the source. Read the source again for each number, name, path, order, and for each absolute word such as `only`, `every` or `never`.
   - No other document contradicts the changed text. Search the repository for each term and value that you changed.
   - `pre-commit run --files <changed files>` passes. The `lychee` hook checks the links and anchors in those files.
   - When you renamed or removed a file or a heading, `pre-commit run lychee --all-files` passes. The broken links are in files that you did not change.

## Homes

| Fact | Home |
| --- | --- |
| Layout, prerequisites, Control Node setup, and the rules for all Ansible runs | `README.md` at the repository root |
| The contexts and the relations between contexts | `GLOSSARY-MAP.md` |
| The terms of one context, with their `_Avoid_` lists | `GLOSSARY.md` of that context |
| The playbook of Baseline or of one Service, its prerequisites, and how to run it | `README.md` of that context |
| What one role does, its requirements and variables | `README.md` of the role |
| The Hosts, their Platform, and their hardware | `inventory/` |
| The reason for a decision that applies to one context | An ADR in `<context>/docs/adr/` |
| The reason for a decision that applies to more than one context | An ADR in `docs/adr/` |

A `GLOSSARY.md` holds definitions only. Put procedures and commands in a README, and link to the README from the definition.

A relation inside one context belongs to that context's documents, not to `GLOSSARY-MAP.md`.

Never copy Host facts from `inventory/` into another file. Link to the inventory file instead.

## Values

The code is the source of truth. A document that copies a value from the code goes stale when the code changes.

- For a value that changes, such as a version, a path or a limit, link to the file and key that hold it. Example: "`admin_user_name` in `inventory/group_vars/all.yml` sets the name".
- Write what the code cannot tell: the reason, the order, the hidden dependency.
- Describe the system as it is now. Write each sentence so that it stays true until the code changes. Leave out dates, plans, "today", "earlier", "this replaces", and references to PRs or issues.

## Terms

- Use the terms in the glossaries with their capital letters, for example Host, Platform, Admin User and Service.
- Give each word one meaning in the repository. Before you use a word in a new meaning, search the glossaries for it.
- Ask the user before you add a term to a glossary.

## Style

- Write in ASD-STE100 Simplified Technical English. Use short sentences and the active voice.
- Use plain text and Markdown. Never use emojis.
- Copy the section order of a sibling document of the same kind. A context README has: Prerequisites, First run, Later runs, then any sections specific to the context.
- Use a table for paths, playbooks, variables and ports.
- Give each heading in a file a unique text.
- Use relative links between files in the repository.

## Commands

- Name the directory where the commands start. Ansible commands start at the repository root, because `ansible.cfg` sets paths relative to the root.
- Put `uv run` before each Ansible command.
- Show the `--check --diff` run before the run that changes a Host.
- Use placeholders in angle brackets, for example `<host>`, for values that the user supplies.

## ADRs

- An ADR is a record. Change only its links and its number. Record a changed decision in a new ADR.
- Each ADR directory has its own numbers. Give a new ADR the next free number in its directory. Each number occurs once in a directory.

## Removal

When you remove or rename a document or a heading, update every reference to it in the same change.
