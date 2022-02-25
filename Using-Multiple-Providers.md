# Wiki page WIP

The `kubernetes-dns-sync` daemon supports multiple [DNS provider blocks](Configuring-Providers)
in a single configuration file.

When there are multiple providers, each of them are operated on individually.
Each provider will receive the combined DNS names from all configured sources.
So if a DNS zone exists in more than one provider, the records will get duplicated across them.

Notably, there is not yet support for configuring unlike DNS zones of the same FQDN.
This is relevant when building split-horizon (aka multi-view or split-view) DNS setups.
Each 'view' would need its own `kubernetes-dns-sync` deployment to enable unlike records.

## Multi-Provider Example

For example, let's say that you have these ingresses:

```
> kubectl get ingress --all-namespaces
NAMESPACE  NAME     CLASS      HOSTS           ADDRESS
blog       www-fe   internet   mychat.com      1.1.8.8
chat       www-fe   internet   mychat.app      1.1.8.8
chat       api-fe   internet   api.mychat.app  1.1.8.8
```

Our `Ingress` documents specify hosts underneath two different domain names.
If your domain names aren't all hosted on the same DNS provider,
e.g. if one uses AWS Route53 and the other Cloudflare,
then `kubernetes-dns-sync` will be able to
manage both of your providers from the same deployment.

