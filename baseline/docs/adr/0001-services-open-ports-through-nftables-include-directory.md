# Services open ports through the nftables include directory

Baseline owns the main nftables ruleset and includes every file in `/etc/nftables.d/*.nft`. A Service that needs an open port puts its own rule file in that directory and reloads nftables. We rejected a shared variable list of ports that Baseline renders, because Baseline would then read Service data, and Baseline must never depend on a Service.

## Consequences

- Every Service depends on this include directory. If Baseline changes the directory or the chain names that rule files use, every Service must change too.
- A Service rule file must be valid on its own. An invalid file stops the full ruleset from loading.
- A Service rule file can also define its own table, for example for NAT. Baseline flushes the full ruleset and then loads the include directory, so the Service table is created again on each load.
