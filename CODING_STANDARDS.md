# Coding Standards

These rules apply to all Ansible code in this repository: Baseline and every Service.

## Roles and tasks

- **Install a package in the first role that needs it.** A task must not depend on a package that a later role installs.
- **Put package tasks in `tasks/<platform>.yml`.** `tasks/main.yml` includes `{{ platform }}.yml`. Baseline roles show the pattern.
- **Declare role dependencies.** A role that uses variables or facts from another role lists that role in `meta/main.yml`. Do not depend on the order of roles in the playbook.
- **Put shared keywords in a `block`.** When tasks share `become`, `become_user`, `environment`, or `when`, put these keywords on one `block`. This also applies to handlers: each task in a handler block is a handler.

## Check mode

- **The playbook must run with `--check --diff` on a new Host.** In check mode, an object that an earlier task creates does not exist yet, for example a user or its systemd manager. Guard the tasks that need it with a condition, and skip them in check mode.

## Services and handlers

- **Reload, do not restart, when the unit supports reload.** A restart interrupts the clients. Restart only when the unit file changes.
- **Bind-mount directories, not single files, into containers.** Ansible `template` and tools such as `install` replace a file with a new file. A container that mounts the single file keeps the old file, and a reload loads the old configuration.

## Names

- **Use glossary terms in code.** Role names, variable names, and task names use the terms in `GLOSSARY-MAP.md` and the glossaries it points to. Before you name a new concept in code, add its term to the glossary of the context.

## Documentation

- **Refer to inventory variables by name.** Documentation, READMEs included, gives the variable name and the file that sets it. Do not copy the value.

## Decisions

- **Record Host changes outside the include directory in an ADR.** A Service can open ports through the nftables include directory (see `baseline/docs/adr/0001-services-open-ports-through-nftables-include-directory.md`). Any other change that a Service makes to Host-wide behavior, for example a kernel parameter, needs an ADR in the context of the Service. Package installs do not need an ADR.
