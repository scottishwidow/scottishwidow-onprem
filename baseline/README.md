# Baseline

Configuration that every Host gets: initial setup, packages, and hardening.

The playbook is `baseline/ansible/site.yml`. It stops on a Host that is not in a supported Platform group. The `baseline_supported_platforms` list in the playbook gives the supported Platforms.

## Prerequisites

Do the [prerequisites in the root README](../README.md#prerequisites) first. Then, for each Host:

1. Install a supported Platform on the Host.
2. Create the Admin User during the installation. `admin_user_name` in `inventory/group_vars/all.yml` sets the name. The Admin User must have sudo access.
3. Add the Host to the correct Platform group in `inventory/hosts.yml`.
4. Make sure that the Host name in the inventory resolves from the control node, through DNS or an entry in `~/.ssh/config`.
5. Copy the public key to the Host and accept the Host key:

   ```sh
   ssh-copy-id -i <public_key_path> <admin_user_name>@<host>
   ```

   `<public_key_path>` is the value of `admin_user_ssh_public_key_path`. `ansible.cfg` enables host key checking, so the Host key must be in `~/.ssh/known_hosts` before Ansible connects.

## First run

Before the first run, sudo on the Host asks for a password. Use `--ask-become-pass`:

```sh
uv run ansible-playbook baseline/ansible/site.yml --limit <host> --check --diff --ask-become-pass
uv run ansible-playbook baseline/ansible/site.yml --limit <host> --ask-become-pass
```

The first run gives the Admin User passwordless sudo. It also disables SSH password authentication, so only the key can log in after this run.

## Later runs

```sh
uv run ansible-playbook baseline/ansible/site.yml --check --diff
uv run ansible-playbook baseline/ansible/site.yml
```
