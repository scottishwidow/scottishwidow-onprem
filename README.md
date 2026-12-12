# scottishwidow-onprem

Configuration for the Services and Hosts of a homelab, managed with Ansible.

## Layout

| Path | Content |
| --- | --- |
| `baseline/` | The Baseline. See [`baseline/README.md`](baseline/README.md). |
| `nextcloud/` | The Nextcloud Service. See [`nextcloud/README.md`](nextcloud/README.md). |
| `inventory/` | The Hosts, their Platform, and their hardware. |
| `docs/` | Agent documentation. |

Each Service has its own top-level directory. [`GLOSSARY-MAP.md`](GLOSSARY-MAP.md) gives the relations between Baseline and the Services.

## Prerequisites

On the Control Node, install:

- [uv](https://docs.astral.sh/uv/). uv installs the Python version and the Ansible packages that `pyproject.toml` specifies.
- [pre-commit](https://pre-commit.com/), to run the linters before each commit.
- [Docker](https://docs.docker.com/engine/install/). The `lychee` pre-commit hook runs in a container to check the links in Markdown files.

You also need an SSH key pair. `admin_user_ssh_public_key_path` in [`inventory/group_vars/all.yml`](inventory/group_vars/all.yml) sets the path of the public key. The private key has the same path without `.pub`.

You also need the Ansible Vault password in `~/.ansible/homelab-vault-password`, with mode `0600`. `vault_password_file` in [`ansible.cfg`](ansible.cfg) sets this path. Ansible and ansible-lint stop if the file does not exist.

## Set up the Control Node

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

Baseline and each Service have a `README.md` with their playbook and the steps that apply to them only. See [`baseline/README.md`](baseline/README.md) and [`nextcloud/README.md`](nextcloud/README.md).

## Hosts

See [`inventory/hosts.yml`](inventory/hosts.yml) and `inventory/host_vars/`.

## Terms

See [`GLOSSARY-MAP.md`](GLOSSARY-MAP.md).
