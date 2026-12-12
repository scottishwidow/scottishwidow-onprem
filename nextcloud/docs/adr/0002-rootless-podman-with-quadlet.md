# Rootless Podman with Quadlet

Nextcloud runs as one pod in rootless Podman, as a dedicated user. Quadlet units start it from systemd. We chose this because no daemon runs as root, a container escape does not give root on the Host, and systemd starts the pod without an extra service manager. Rootless Podman also uses user-space networking, so it does not forward traffic and adds no firewall rules. Thus it works with the Baseline nftables ruleset, which flushes all rules on load and drops forwarded traffic. The Service opens its port through the include directory (see [Baseline ADR 0001](../../../baseline/docs/adr/0001-services-open-ports-through-nftables-include-directory.md)).

## Considered Options

- Docker with bridge networking: rejected. Its daemon runs as root. Its own nftables tables are also deleted by `flush ruleset` each time Baseline reloads nftables.
- Docker with host networking and `"iptables": false`: rejected. It keeps Compose, but the daemon runs as root, and each container binds to host ports directly.
