# scottishwidow-onprem

Configuration for the services and hosts of a homelab, managed with Ansible.

## Layout

| Path | Content |
| --- | --- |
| `baseline/` | Configuration that every Host gets: initial setup, packages, and hardening |
| `nextcloud/` | The Nextcloud Service |
| `inventory/` | The Hosts, their Platform, and their hardware |
| `docs/` | Agent and decision documentation |

Each Service has its own top-level directory. A Service depends on Baseline. Baseline never depends on a Service.

## Hosts

See `inventory/hosts.yml` and `inventory/host_vars/`.

## Terms

See `GLOSSARY-MAP.md`.
