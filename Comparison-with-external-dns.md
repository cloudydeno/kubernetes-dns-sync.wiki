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

### Why make another external-dns?

I tried using `external-dns` for more serious DNS management
(records for a whole zone; such as managing apex records pointing to dual-stack CDNs)
in late 2020 and ran into numerous issues:

1. Lack of `AAAA` support from most sources
    1. For example: If a node has an IPv6 `ExternalIP`, external-dns tries adding as an `A` anyway (which fails)
    1. [Open issue: Tracking for `ingress`](https://github.com/kubernetes-sigs/external-dns/issues/2300)
    1. [Open issue: Tracking for `service`](https://github.com/kubernetes-sigs/external-dns/issues/1812)
1. Lack of `AAAA`, `TXT` or `MX` 'planning' support overall
    1. external-dns can't be used to manage email even with the CRD source :(
    1. [Open PR: adding `AAAA` specifically](https://github.com/kubernetes-sigs/external-dns/pull/2461)
    1. [Merged in 2021: Support for `NS` specifically](https://github.com/kubernetes-sigs/external-dns/pull/2439)
1. Lack of partial ownership - won't add `A` to the apex record if any `TXT`s already exist there
    1. [Open PR: tying record types into the registry](https://github.com/kubernetes-sigs/external-dns/pull/2157)
1. CRD source lacks event stream support
    1. [Open PR: adding CRD watching](https://github.com/kubernetes-sigs/external-dns/pull/2220)
1. CRD source doesn't provide strong feedback in Status key
    1. [Closed-as-stale issue: request for stronger Status](https://github.com/kubernetes-sigs/external-dns/issues/2092)
1. Need to run multiple external-dns instances for multi-provider, differing annotation filters, etc
    1. I was up to 5 for a split-horizon horizon... Should only be 2 at most
    1. [Open issue: Support multiple providers via a CRD operator](https://github.com/kubernetes-sigs/external-dns/issues/1961)
1. Individual providers like Vultr can be quite behind
    1. Vultr provider entirely lacks multiple-target support (DNS round-robin)
        * Can't find an issue for this as of Feb 2022
    1. Vultr provider continuously updates on invalid TTL
        * Can't find an issue for this as of Feb 2022
    1. Vultr provider was using v1 of their API and making repetitive API calls; v2 is the latest API version
        1. [Merged in 2021: use Vultr v2](https://github.com/kubernetes-sigs/external-dns/pull/2121)

After trying to refactor enough to support several of these needs,
I decided to to my hand at a from-scratch replacement.
I ended up learning a fair bit about the related issues in the process!
