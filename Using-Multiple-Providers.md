# Wiki page WIP

The `kubernetes-dns-sync` daemon supports multiple [DNS provider blocks](Configuring-Providers)
in a single configuration file.

When there are multiple providers, each of them are operated on individually.
Each provider will receive the combined DNS names from all configured sources.
So if a DNS zone exists in more than one provider, the records will get duplicated across them.

## Multi-Provider Example

For example, let's say that you have these ingresses:

```
kubectl get ingress
NAMESPACE  NAME     CLASS      HOSTS                  ADDRESS
chat       www-fe   internet   nagios.devmode.cloud   192.248.184.195
chat       api-fe   internet   api.skychat.app        192.248.184.195
```