
## `TXT` Registry

The record registries for external-dns and kubernetes-dns-sync have a lot in common.
Very similar records are created by both projects,
however the actual implementations are very different nowadays.

Once `external-dns` creates a registry `TXT`, it basically leaves the record alone.
So if the record becomes outdated (e.g. the source Kubernetes resource changes),
it sorta stays that way.

The approach that `kubernetes-dns-sync` takes is to run registry records
through the same comparison engine that the other records go through.
So it will maintain its own `TXT` records as needed.

### Registry Compatibility

This project is mostly compatible with inheriting DNS records in a zone
previously managed by external-dns.

The primary difference is that each record type is now explicitly registered/owned.
This means that if a managed subdomain (FQDN) also has extra records such as `MX` in the provider,
`kubernetes-dns-sync` will initially assume it is supposed to manage the extra records.

This record type ownership is only a concern when inheriting `external-dns` registry records.
It's highly recommended to run `kubernetes-dns-sync` **without** the `--yes` parameter during first setup.
