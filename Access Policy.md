## Overview

## Enable OPA

<details>
  <summary>One time setup to bring up OPA</summary>
<br />

1. Configure global settings for OPA sidecar. Can be over-written on a per-service basis. <br />
   Following provides a sample configuration

```yaml
# values.yaml with global settings
global:
  titanSideCars:
    imageRegistry: gcr.io/cloud-tools-images
    opa:
      enabled: false
      imageName: opa
      imageTag: v1.4.0
```
<br />

2. Configure OPA policy for token interpretation if token with custom format is used

By default, titan's opa implementation expects `Authorization` header with `Bearer` token where all claims are normal json attributes. If this is not true, then a custom opa policy must be supplied that parses the token and exposes all usable claims under a `token` object accesible via `token.` prefix.

For example, in following token payload, the 'custom_claim' is an stringified json. If a policy check is required on the 'privs' or 'scope' attributes in the stringified json, then a custom policy must be declared exposing them as first class json attributes.

```json
{
  "custom_claim": "{\"scope\":\"system\",\"privs\":\"read_users create_users\"}",
  "iss": "https://example.com",
  "exp": 1628805673,
  "iat": 1628719273,
  "jti": "lTe3-KPMQGyYaSXTBpLbgQ"
}
```

Following sample policy handles above payload
```yaml
# values.yaml with global settings
global:
  titanSideCars:
    opa:
      customPolicies:
        tokenSpec: |
          package authz.token
          import input.attributes.request.http as request
          default authz_header = ""
          authz_header = trim_space(request.headers.authorization)
          token_raw = claims {
            startswith(authz_header, "Bearer ")
            [_, encoded] := regex.split("[ ]+", authz_header)
            [_, claims, _] := io.jwt.decode(encoded) 
          } else = claims {
            [_, claims, _] := io.jwt.decode(authz_header) 
          } else = claims {
            claims := {"custom_claim": "{}", "jti": "null", "iss": "null"}
          }
          token = {
            "custom_claim": json.unmarshal(token_raw.custom_claim),
            "iss": token_raw.iss,
            "jti": token_raw.jti
          }
```

<br />

3. Enable opa side-car on a per-service basis for services that require OPA

```yaml
# service's values.yaml
titanSideCars:
  opa:
    enabled: true
```

Apart from authorization checks, OPA sidecar is also leveraged to enable ratelimiting on attributes from payload and token and request enrichment. 


</details>


## Config Reference

## Examples




