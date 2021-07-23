## Ingress

```yaml
# parent: titanSideCars.ingress

    tokenCheck:     bool
    accessPolicy:   IngressAccessPolicy
    routes:         []IngressRoute
```



### accessPolicy
([IngressAccessPolicy](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/routings.md#ingressaccesspolicy), optional) Configures the default access check behaviour for all incoming requests

### routes
([][IngressRoute](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/routings.md#ingressroute), optional)