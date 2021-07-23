## Examples

<details>
  <summary>Following examples guide through various ratelimit scenarios!</summary>
<br />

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


</details>

---

## Initial Setup

<details>
  <summary>One time setup to bring up required sidecars!</summary>
<br />

0. It's assumed that envoy sidecar has already been set-up and enabled.

1. Configure token issuers


</details>

---

## Config Reference

```yaml
# titanSideCars.

  ingress:
    tokenCheck:     bool
    routes:
    - match:        RouteMatch
      tokenCheck:   bool
```

<details>
  <summary>Details!</summary>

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