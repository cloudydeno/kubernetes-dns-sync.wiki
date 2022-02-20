[external-dns](https://github.com/kubernetes-sigs/external-dns)
is an established project in the Kubernetes ecosystem.
It's widely used in production environments
to publish DNS records from all kinds of Kubernetes sources.
The project was started in 2017 and is owned by the
[Kubernetes Network Special Interest Group](https://github.com/kubernetes/community/tree/master/sig-network).

Meanwhile, `kubernetes-dns-sync` is a personal project started in 2020
to solve several problems that `external-dns` had trouble handling.
Because the codebase is smaller and younger, and supports less providers,
`kubernetes-dns-sync` can be more easily refactored.

## Project Scopes

As discussed in [#1923 External-dns project scope](https://github.com/kubernetes-sigs/external-dns/issues/1923),
the primary focus of `external-dns` is managing `A` and `CNAME` records.
The project focuses on handling as many Kubernetes use-cases as possible
*as long as* they involve `A` or `CNAME` records.

[octodns](https://github.com/octodns/octodns), a Python project, is referenced
as an example of a tool better suited for managing more of a DNS zone.
It doesn't do anything Kubernetes specific and the OSS distribution focuses
on static records such as redirect domains, email hosting, and `TXT` verifications/SPF.
The project also supports copying between providers.

`kubernetes-dns-sync` tries to stand in between the two projects.
We support several common Kubernetes -> DNS use-cases,
which includes a CRD source to allow for arbitrary records.
So you can have Ingresses furnishing `CNAME` or `A`/`AAAA` records
alongside `CRD`s furnishing `MX`s for email and `TXT`s for verifications.

With the scope compromise, a Kubernetes cluster is now capable of managing
all of the records in a given DNS zone.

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
