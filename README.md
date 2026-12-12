# scottishwidow-onprem

Configuration for the services and hosts of a homelab, managed with Ansible.

## Layout

| Path | Content |
| --- | --- |
| `baseline/` | Configuration that every Host gets: initial setup, packages, and hardening. See `baseline/README.md`. |
| `nextcloud/` | The Nextcloud Service |
| `inventory/` | The Hosts, their Platform, and their hardware |
| `docs/` | Agent and decision documentation |

Each Service has its own top-level directory. A Service depends on Baseline. Baseline never depends on a Service.

## Prerequisites

On the control node, install:

- [uv](https://docs.astral.sh/uv/). uv installs the Python version and the Ansible packages that `pyproject.toml` specifies.
- [pre-commit](https://pre-commit.com/), to run the linters before each commit.
- [Docker](https://docs.docker.com/engine/install/). The `lychee` pre-commit hook runs in a container to check the links in Markdown files.

You also need an SSH key pair. `admin_user_ssh_public_key_path` in `inventory/group_vars/all.yml` sets the path of the public key. The private key has the same path without `.pub`.

## Set up the control node

Run these commands from the repository root:

```sh
uv sync --locked
pre-commit install
```

## Run Ansible

- Run all Ansible commands from the repository root. `ansible.cfg` sets the inventory and the roles path relative to the root.
- Use `uv run` before each Ansible command, so that the locked versions run.
- Run a playbook with `--check --diff` first. Read the diff, then run the playbook without `--check`.

```sh
uv run ansible-inventory --graph
uv run ansible-playbook <playbook> --check --diff
uv run ansible-playbook <playbook>
```

Each Service and Baseline have a `README.md` with their playbook and the steps that apply to them only.

## Hosts

See `inventory/hosts.yml` and `inventory/host_vars/`.

## Terms

See `GLOSSARY-MAP.md`.
