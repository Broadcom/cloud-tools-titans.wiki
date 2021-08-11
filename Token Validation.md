## Overview

## Issuer Setup

<details>
  <summary>One time setup to configure supported token issuers!</summary>
<br />

1. Configure global settings for supported token issuers as in following sample configuration

```yaml
# values.yaml with global settings
global:
  titanSideCars:
    issuers:
    - issuer: https://demo.com
      jwks: https://demo.com/oauth2/keys
      cluster: demo
```
The above configuration can be over-written on a per service basis.  <br />
If issuers array has more than one entry, token will be considered valid if it matches any configured issuer.

</details>

## Config Reference

<details>
  <summary>Click to expand!</summary>


### Issuer

```yaml
# titanSideCars.issuers[].
  issuer:   string
  jwks:     string
  cluster:  string
```

### issuer
(string, required) Token issuer name

### jwks
(string, required) Uri to fetch public key JWKS to verify the token signature

### cluster
(string, required) Name of cluster to use to fetch the JWKS. The specified cluster should already be configured under `titanSideCars.envoy.clusters` cluster map

---

### TokenCheck

```yaml
# titanSideCars.
  ingress:
    tokenCheck:     bool
    routes:
    - match:        RouteMatch
      tokenCheck:   bool
```


### ingress.tokenCheck
(bool, default false) Controls token validation. <br />
If set to true, token validation is performed on all incoming requests. Token validation can be skipped on a per route basis. <br />
If set to false, token validation is skipped by default unless enabled for specific requests on a per route basis.

### routes[].match
([RouteMatch](LINK_ME), required)

### routes[].tokenCheck
(bool, optional) Controls enablement of token validation for matching requests. This flag works in conjunction with `titanSideCars.ingress.tokenCheck` flag. <br />
If ingress level flag is set to true then setting this to false with disable token validation for matching requests. <br />
If ingress level flag is set to false then setting this to true with enable token validation for matching requests.

</details>

## Examples

### Example 1
Enable by default and disable for specific routes

```yaml
titanSideCars:
  ingress:
    tokenCheck: true
    routes:
    - match:
        prefix: /myapp/status
      tokenCheck: false
```
Above will skip token validation for requests starting with `/myapp/status`

### Example 2
Disable by default and enable for specific routes

```yaml
titanSideCars:
  ingress:
    tokenCheck: false
    routes:
    - match:
        prefix: /myapp/objects
      tokenCheck: true
```
Above will enforce token validation for requests starting with `/myapp/objects`

---
