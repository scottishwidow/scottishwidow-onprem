# Rootless Podman with Quadlet

Nextcloud runs as one pod in rootless Podman. Quadlet units start it from systemd. Rootless Podman uses user-space networking, so it does not forward traffic and adds no firewall rules. Thus it works with the Baseline nftables ruleset, which flushes all rules on load and drops forwarded traffic. The Service opens its port through the include directory (see `baseline/docs/adr/0001-services-open-ports-through-nftables-include-directory.md`).

## Considered Options

- Docker with bridge networking: rejected. It needs forwarded traffic and its own firewall rules, and a Baseline change to permit them would make Baseline depend on a container runtime.
- Docker with host networking and `"iptables": false`: rejected. It keeps Compose, but the daemon runs as root, and each container binds to host ports directly.
