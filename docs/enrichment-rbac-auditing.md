# Enrichment, RBAC and Auditing

Enrichment, RBAC and Auditing functionalities are provided from new enrichment envoy wasm filter implemented using RUST language

Here are configurations to enable each function:

### Global configurations

Global configirations to change some default settings using by wasm filtter to support required fuctioanlties or change the default behavior 

```yaml
global:
  titanSideCars:
    ingress:
      enrichment:
        auth_host: "authmgmt" # default to authmgmt cluster if not set, SPS Authorization Management Service. It is required to support SPS 2.0 token when token contains large set of privileges
        auth_address: "authmgmt" # default to authmgmt address if not set,,it should be set to per environmenet setting (e.g. api.saas.broadcomcloud.com for production) if calling from outside of SPS namespace
        identity_host: "identity" # default to identity cluster if not set, SPS Identity Service. It is required to support the K8 workload identity integration
        identity_address: "identity" # default to identity address if not set,it should be set to per environmenet setting (e.g. api.saas.broadcomcloud.com for production) if calling from outside of SPS namespace
        max_page_size_enforce: false # default to false if not set, Reject any request/response body larger than "max_page_size" with HTTP status code 413 if it is set to true
        max_page_size: 4096 # default to 4096 if not set
      disableAudit: false # defaut to false if not set, set to true to disable all auditings per environment.
      disableRbac: false # defaut to false if not set, set to true to disable all rbac per environment.
      disableEnrich: false # defaut to false if not set, set to true to disable all enrich per environment.

```

It can be overridden using service values as below

```yaml
titanSideCars:
  ingress:
    enrichment:
      max_page_size_enforce: true 
      max_page_size: 8192
      disableAudit: true # disable audit for all APIs of this service
```

### Enrichment - Per route setting

Inject a header with a value from a claim inside the token or any header value

```yaml
titanSideCars:
  ingress:
    routes:
    # for any request API path with prefix "/myapp/objects"
    - match:
        prefix: /myapp/objects
      enrich:
        actions:
        # extract the claim jit of access token and inject a http request header "x-epmp-jwt-jti" with its value
        - action: extract
            from: token.jti
            to: x-epmp-jwt-jti
        # extract the claim privs of access token and inject a http request header "x-epmp-priv-validated" with value "true" if the claim contains string "managed_domain"
        - action: extract
            from: token.privs
            to: x-epmp-priv-validated
            if_contain: "managed_domain" # other supported condition operators are "if_start_with" and "if_eq"
            with: "true"
    # for any POST request API path with prefix "/oauth2/tokens"
    - match:
        prefix: /oauth2/tokens
        headers:
        - key: ":method"
          eq: POST            
      enrich:
        actions:
        # extract the header value from the request header "Authorization" and inject a http request header "x-auth-client-id" 
        # with the value from the following transformations
        - action: extract
          from: header.Authorization
          transforms:
          # trim prefix of the value of http request header "Authorization" and pass the result to the next function
          - func: trim_prefix
            parameters:
            - "Basic "
          # perform base64_decode the output from previous function and pass the result to the next function
          - func: base64_decode
          # perform scanf from the output from previous function based on the specified pattern and pass the value of %s 
          # to the http request header " x-auth-client-id"
          - func: scanf
            parameters:
            - "%s:%_"
          to: x-auth-client-id
        # extract the header value from the request header "x-auth-client-id" and inject a http request header "x-auth-domain-id" 
        # with the value from the following transformations
        - action: extract
          from: header.x-auth-client-id
          transforms:
          # perform scanf from the output from previous function based on the specified pattern and pass the value of %s 
          # to the http request header " x-auth-client-id"
          - func: scanf
            parameters:
            - "O2ID.%_.%s.%_"
          to: x-auth-domain-id
```

### RBAC - Per route setting

Perform role base access control on HTTP request API
Return http status *403* with error message indicating which rbac policy is not satisfied 

* Access control is defined through a list of **or** policies

#### **rbacs.policies**
* A policy is consisted of a list of **and** rules

| Attribute | Description | Required | example | Comments | 
| --------- |:----------- |:-------- |:-------- |:-------- |
| name | Optional policy name | No | check for role access | | 
| message | Optional message when the access is denied | No | Missing prvivlege write role | Default to return the status code **403** with message "Insuffcient permission" |
| rules | a list of **and** rules | Yes | | |

#### Rule
##### A rule is defined as below
* lop: Left operand
* op: operator
* rop: optional right_operand 
* val: optional value
* inv: optional invert the rule result
   
| operand | Description | example | Comments | 
| ------- |:----------- |:------- |:-------- |
| request.host | http request host value| request.host | | 
| request.method | http request method value| request.method  | | 
| request.path | http request path value| request.path  | | 
| | identify a reosurce id as the operand | request.path\[/authmgmt/v3/roles/{}](0)  | | 
| | identify a reosurce id as the operand | request.path\[/authmgmt/{}/roles/{}](1)  | match any api version | 
| request.query[] | http request host value| request.query[scope] | | 
| request.token[] | http request token's attribute value| request.token[privs] | | 
| request.headers[] | http request header attribute | request.headers[x-epmp-customer-id] || 
| request.body[] | http request body attribute| request.body[customer-id] | Note: future, not supported yet |

##### Supported operators
* Note: Do NOT use double quote around the attribute or value
  
| op | Description | example | Comments | 
| ---|:----------- |:------- |:-------- |
| eq | Exact match| token[client_id] **eq** request.path[/oauth2/clients/{:id}]| | 
| sw | Start with, prefix match | request.path **sw** /oauth2/clients/ | | 
| ew | End with, suffix match | | |
| co | contain | token[scope] **co** "customer" | partial string match | |
| has | has the rop or val in the lop | token[scope].split( ) **has** "customer" | turn lop into a []string split by a delimiter and look up rop or value in the list |  
| ex | exists | request.headers[x-empm-partition-id] **ex** | **x-epmp-partition-id** header exists | 


```yaml
titanSideCars:
  ingress:
    routes:
    # for any GET request API path with prefix "/events"
    - match:
        prefix: /events
        headers:
        - key: ":mathod"
          eq: "GET"
      rbac:
        policies:
        # allow if the privs of the token contains "view_events" 
        # and the scope of the token contains "system"
          - name: view_events_system
            rules:
              - lop: request.token[privs]
                op: "co"
                val: view_events
              - lop: request.token[scope]
                op: "co"
                val: system
        # allow if the privs of the token contains "view_events" 
        # and the scope of the token contains "customer" 
        # and the value of request header "x-epmp-customer-id" equals to the value of the customer_id of the token 
          - name: view_events_customer
            rules:
              - lop: request.token[privs]
                op: "co"
                val: view_events
              - lop: request.token[scope]
                op: "co"
                val: customer
              - lop: request.headers[x-epmp-customer-id]
                op: "eq"
                rop: request.token[customer_id]
        # allow if the privs of the token contains "view_events" 
        # and the value of request header "x-epmp-customer-id" equals to the value of the customer_id of the token 
        # and the value of request header "x-epmp-domain-id" equals to the value of the domain_id of the token 
          - name: view_events_domain
            rules:
              - lop: request.token[privs]
                op: "co"
                val: view_events
              - lop: request.headers[x-epmp-customer-id]
                op: "eq"
                rop: request.token[customer_id]
              - lop: request.headers[x-epmp-domain-id]
                op: "eq"
                rop: request.token[domain_id]
```

### Audit - Per route setting

Produce auditing logging into envoy access and application log with marker "x-auth-audit-event" and additionalInfo encoded in json string
* What can be included into additioanlInfo?
  * request and response header
  * request and response body
    * Limitation
      * Only process request/response body when "Content-Type" is "application/json"
      * Skip processing large request/response body if it is over 4K bytes
        * Size limit can be changed, **see max_page_size** setting in the **global configuration** section above 
    * Warning
      * Support auditing entire request and response body
        * Should only enable on knwon small size of request and response body
        * Anyone violates the warning will be holding accountable

```yaml
titanSideCars:
  ingress:
    routes:
    # for any request API path with prefix "/myapp/objects"
    - match:
        prefix: /myapp/objects
      # enable auditing for this API 
      # envoy access logging line for this API will be marked with "x-auth-audit-event": true
      audit:
        enabled: true
    # simple example
    # for any POST request API path with prefix "/identity/v1/authentication"
    - match:
        prefix: /identity/v1/authentication
        headers:
        - key: ":method"
          eq: POST
      # enable auditing for this API 
      # envoy access logging line for this API will be marked with "x-auth-audit-event": true
      # Will log a line into envoy application log with marker ["x-auth-audit-event": "true"]
      # and extract values from the list of additionalInfo and appended with "additionalInfo: [jsonencode(values from additionalInfo)]"   
      audit:
        enabled: true
        additionalInfo:
        - request.body[email]
        - response.body[scope]
        - request.headers[x-epmp-domain-id]
    # Nest json object example
    # for any POST request API path with prefix "/v5/users"
    - match:
        prefix: /v5/users
        headers:
        - key: ":method"
          eq: POST
      audit:
        enabled: true
        additionalInfo:
        - request.body[email]
        - request.body[roles][0][name]
        - request.body[roles][0][privileges]
        - response.body[id]
    # Array json object example
    # for any GET request API path with prefix "/v5/roles"
    - match:
        prefix: /v5/roles
        headers:
        - key: ":method"
          eq: GET
      audit:
        enabled: true
        additionalInfo:
        - response.body[0][name]  # log the first role object's name in the list of 
        - response.body[1][privileges] # log the second role object's privileges list
    # Logging entire request and response body
    # for any GET request API path with prefix "/v5/roles"
    - match:
        prefix: /identity/maintenance/v1/domain_remapping
        headers:
        - key: ":method"
          eq: POST
      audit:
        enabled: true
        additionalInfo:
        - request.body  # log the entire request body
        - response.body # log the entire response body
```

### Example - put all together

```yaml
titanSideCars:
  ingress:
    routes:
    - match:
        prefix: /myapp/objects
      enrich:
        actions:
        - action: extract
            from: token.jti
            to: x-epmp-jwt-jti
        - action: extract
            from: token.privs
            to: x-epmp-priv-validated
            if_contain: "managed_domain"
            with: "true"
      rbac:
        policies:
          - name: view_objects
            rules:
              - lop: request.token[privs]
                op: "co"
                val: view_objects
              - lop: request.token[scope]
                op: "co"
                val: system
      audit:
        enabled: true
```