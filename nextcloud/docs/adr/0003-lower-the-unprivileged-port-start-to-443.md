# Lower the unprivileged port start to 443

The rootless pod must publish port 443, but by default only root can bind ports below 1024. The Service puts its own sysctl drop-in on the Host that sets `net.ipv4.ip_unprivileged_port_start=443`. We accept that any unprivileged process can then bind ports 443 to 1023, because the Host has one human user and the drop-in is one line.

## Considered Options

- Publish port 8443 and redirect 443 to it in a Service-owned nftables table: rejected. It works with Baseline as it is, but it adds a NAT table, and the redirect does not apply to connections from the Host itself.

## Consequences

- The drop-in is a Service file outside the nftables include directory (see [Baseline ADR 0001](../../../baseline/docs/adr/0001-services-open-ports-through-nftables-include-directory.md)). Baseline must not set this key.
- The drop-in must sort after the Baseline drop-in, because the last file that sets a key wins.
