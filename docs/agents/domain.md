# Domain Docs

How the engineering skills use the domain documentation of this repository.

## Files to read first

Read these files before you explore the code:

- [`GLOSSARY-MAP.md`](../../GLOSSARY-MAP.md). It points to one `GLOSSARY.md` for each context. Read each glossary that applies to the topic.
- The ADRs in `docs/adr/`. They record decisions that apply to more than one context.
- The ADRs in `<context>/docs/adr/`, for example `nextcloud/docs/adr/`. They record decisions that apply to one context.

Some of these directories do not exist yet. If a file or directory does not exist, continue. Do not report that it is missing. Do not suggest that you create it. The `/domain-modeling` skill creates these files when a term or a decision is resolved. The `/grill-with-docs` and `/improve-codebase-architecture` skills call it.

## File structure

```text
/
├── GLOSSARY-MAP.md
├── docs/adr/              ← decisions for more than one context
└── <context>/
    ├── GLOSSARY.md
    └── docs/adr/          ← decisions for one context
```

[`DOCUMENTATION.md`](../../DOCUMENTATION.md) gives the home of each kind of fact.

## Use the glossary terms

When your output names a domain concept, use the term from the glossary. This applies to issue titles, refactor proposals, hypotheses, and test names. Do not use a word that the glossary lists under `_Avoid_`.

If the glossary has no term for the concept, do one of these:

- Use the words that the project already uses.
- Write down the gap for `/domain-modeling`.

## Report ADR conflicts

If your output contradicts an ADR, say so clearly. Do not override the ADR silently. Example:

> _Contradicts ADR-0002 (rootless Podman with Quadlet), but it is necessary to open it again because..._
