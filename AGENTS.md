# Agent Workflow Guidelines

This file defines how coding agents should operate in this repository.

## What the project is

A homelab repository. It holds the configuration for everything that runs at home. It is not specific to one Service.

- [`README.md`](README.md#layout) gives the directory layout.
- [`GLOSSARY-MAP.md`](GLOSSARY-MAP.md) gives the contexts and the relations between them. Use the terms in the glossaries that it points to.
- [`inventory/hosts.yml`](inventory/hosts.yml) and `inventory/host_vars/` give the current Host facts. Read them. Do not copy those facts into other files.

## Ansible

**An agent must:**

- **Use Ansible** for all Host and Service configuration.
- **Read `CODING_STANDARDS.md` and obey its rules** before you write or change Ansible code, a Service README, or an ADR.
- **Not assume a container runtime.** Each Service selects its runtime and records it in its own context.
- **Run only read-only commands against a real Host** without approval, for example `ansible-inventory`, `ansible-playbook --check --diff`, and fact gathering.
- **Get explicit user approval** before a playbook run without `--check`, or any other command that changes a Host.

## User Interaction & Documentation Standards

**An agent must:**

- **Be concise.** Write in ASD-STE100 Simplified Technical English.
- **Never document** anything unless asked specifically to do so.
- **Before you write or change documentation**, read [`DOCUMENTATION.md`](DOCUMENTATION.md) and obey it.

## Code Comments

**An agent must:**

- **Write self-documenting code.** Name variables and functions so a comment that restates them is unnecessary.
- **Never reference** chats, PRs, or change logs inside code files.
- **Use comments only when required**, for example:
  - `TODO`/`FIXME` markers tracking outstanding work
  - A short note where behavior is genuinely non-obvious and cannot be made clear by the code itself
- **Keep existing comments.** Update a comment when you change the code it describes. Remove a comment only when it is wrong or obsolete.

## Security

Before adding, removing, or changing a dependency, read [`SECURITY.md`](SECURITY.md) and obey its supply-chain rules.

## Git

**An agent must:**

- **Work in a git worktree.** Before you change files, make sure the session runs in a worktree. If it does not, create a worktree on a new branch for the task. Make all changes in the worktree, never in the main checkout.
- **Stay inside the worktree.** The worktree is the repository. Use relative paths. Files outside the worktree belong to a different branch and give stale results.
- **Treat files you did not create as work of another session.** Several agent sessions can share one worktree. Ask the user before you delete, reset, or discard such files, including untracked files.
- **Ask the user how to continue** when a pre-commit hook fails on files you did not touch.
- **Get explicit user approval before a destructive git command**, for example `git reset --hard`, `git checkout -- .`, `git restore .`, `git clean`, `git stash drop`, or `git push --force`.
- **Commit only project files**: code, tests, requested documentation, and schemas. Keep to-do lists, research notes, and scratch files out of commits.
- **Let pre-commit hooks run.** Fix the cause of a hook failure. Never use `--no-verify`.
- **Check <https://www.githubstatus.com/>** before you retry or change anything after an unexplained git or GitHub failure.
- **Fix review findings and incomplete work in the open PR.** Open a follow-up issue only for work deferred from a feature that is already merged.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `scottishwidow/scottishwidow-onprem` through the `gh` CLI. See [`docs/agents/issue-tracker.md`](docs/agents/issue-tracker.md).

### Triage labels

The repository uses the five default triage labels. See [`docs/agents/triage-labels.md`](docs/agents/triage-labels.md).

### Domain docs

The repository has more than one context. [`GLOSSARY-MAP.md`](GLOSSARY-MAP.md) points to the `GLOSSARY.md` of each context. See [`docs/agents/domain.md`](docs/agents/domain.md).
