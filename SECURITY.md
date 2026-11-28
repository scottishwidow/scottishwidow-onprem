# Security Policy

## Supply-Chain Hygiene

### Pinning

- **Pin Ansible collections and roles** to an exact version or commit SHA in `requirements.yml`.
- **Pin container images to a digest** (`image@sha256:...`), not only to a tag. Put the tag in a comment after the digest.
- **Pin GitHub Actions to a full commit SHA.** Put the version tag in a comment after the SHA.
- **Pin pre-commit hooks to a full commit SHA** in `rev`. Put the version tag in a `# frozen:` comment after the SHA.
- **Pin Python tooling** (for example `ansible-core` and linters) to an exact version. If you use a version constraint, it must allow patch updates only (`~=1.2.3`). Do not use `>=`, `*`, `latest`, or constraints that allow minor or major updates.

### Lock files and installs

- **Commit lock files** (for example `uv.lock`).
- **Install from the lock file only.** Use frozen installs such as `uv sync --locked` or `pip install --require-hashes`.

### Platform packages

- **Install Host packages from the official repositories of the Platform.**
- **Add a third-party package repository only with its signing key** pinned to a fingerprint. Tell the user about each third-party repository and the reason for it.

### New dependencies

- **Verify that a package, collection, role, or image exists** on its official registry before you add it. Check the name for typos and look-alike names. Never add a name that you did not verify.
- **Prefer a built-in Ansible module or an existing dependency** to a new dependency.
- **Tell the user** about each new dependency and the reason for it.
- **Never change dependency versions** as a side effect of other work. Upgrade only when the user asks.

### Integrity

- **Never pipe a remote script into a shell** (for example `curl ... | sh`), on the control machine or on a Host.
- **Never disable integrity checks**, such as TLS verification, checksum verification, or signature verification. Do not use `validate_certs: false`, `--insecure`, `--no-check-certificate`, or `[trusted=yes]` in an apt source.
