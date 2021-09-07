# [Project Titans](https://github.com/Broadcom/cloud-tools-titans)
# Enable Service Mesh On SaaS Natively Without Sweating

## Deployment
### Step 1: Import libary Helm chart into your app Helm chart
<details>
  <summary>Click to expand!</summary>

    Edit your app's Helm *Chart.yaml* to add library Helm chart as dependency, see example below

  ```yaml
  apiVersion: v2
  name: demo-app-1
  version: 1.0.0
  kubeVersion: ">=1.10.0-0"
  description: Helm chart for demo-app-1 Service
  home: https://github.gwd.broadcom.net/SED/demo-app-1
  sources:
  - https://github.gwd.broadcom.net/SED/demo-app-1
  maintainers: 
  - name: Anker Tsaur
    email: anker_tsaur@broadcom.com
    url: https://github.gwd.broadcom.net/SED/demo-app-1
  dependencies:
  - name: titan-mesh-helm-lib-chart
    version: 1.0.0
    repository: https://artifactory-lvn.broadcom.net/artifactory/sbo-sps-helm-release-local
  ```
</details>

 
### Step 2: Include following template functions into your app Helm chart's kubernetes resource templates
<details>
  <summary>Click to expand!</summary>
  
    Edit your `deployment.yaml` to include `titan-mesh-helm-lib-chart.containers`  function under `spec.template.spec.containers`. See example below

  ```yaml
      containers:
  {{ include "titan-mesh-helm-lib-chart.containers" . | indent 6 }}
  ```

    Include `titan-mesh-helm-lib-chart.volumes` function under `spec.template.spec.volumes`. See example below

  ```yaml
      volumes:
  {{ include "titan-mesh-helm-lib-chart.volumes" . | indent 6 }}
  ```

    Edit your `service.yaml` to include `titan-mesh-helm-lib-chart.ports` function under `spec.ports`. See example below

  ```yaml
  ports:
  {{ include "titan-mesh-helm-lib-chart.ports" . | indent 2 }}
  ```

    Append to your `configmap.yaml` to include `titan-mesh-helm-lib-chart.configmap` function. See example below

  ```yaml
  {{ include "titan-mesh-helm-lib-chart.configmap" . }}
  ```
  #### Note: Cert-Manager Dependency (Optional)
  1. The following step is to use cert-manager to create the kubernetes TLS secret for your app's envoy sidecar. 
      * How to setup cert-manager integration with your namespace is out of this document's scope.
      * The name of required TLS secret will be *<app_service_name>-envoy-tls-cert*, e.g. **tokentool-envoy-tls-cert**. 
      * You can add this kuebrnetes TLS secret into the release namespace without using cert-manager. 

  2. Create a new `certificate.yaml` to include `titan-mesh-helm-lib-chart.ports` function. See example below
  ```yaml
  {{ include "titan-mesh-helm-lib-chart.certificate" . }}
  ```
</details>

### Step 3: Edit values.yaml to enable/configure service mesh funcionalities
---
### Use cases and examples
---
#### **Example 1 - Enable inbound HTTPS requests to my HTTP only application**
<details>
  <summary>Click to expand!</summary>

      * Route all https requests from mesh sidecar's listening port 9443 to your app **demo-app-1** on port 8080
      * Setup HTTP heath check path of your app
      * register my application http base path /demo-app-1/

  ```yaml
  titanSideCars:
    envoy:
      clusters:
        local-myapp: # reserved keyword
          # Settings of your local application
          port: 8080  
          healthChecks:
            path: /demo-app-1/status
        remote-myapp: # reserved keyword
          # Settings of your mesh sidecar proxy
          port: 9443 
        routes: # register your app routing path
        - match:
            prefix: /demo-app-1/ 
    ingress:
      enabled:
  ```
</details> 

---
#### **Example 2 - Enable outbound HTTP requests for my app to other service on the service mesh**
<details>
  <summary>Click to expand!</summary>

    In addition to example 1:
      * Route outbound http requests from localhost:9565 for my app to service demo-app-2 and demo-app-3 on the service mesh

  ```yaml
  titanSideCars:
    envoy:
      clusters:
        local-myapp: # reserved keyword
          # Settings of your local application
          port: 8080  
          healthChecks:
            path: /demo-app-1/status
        remote-myapp: # reserved keyword
          # Settings of your mesh sidecar proxy
          port: 9443  
        routes: # register your app routing path
        - match:
            prefix: /demo-app-1/ 
    ingress:
      enabled:
    egress:
      routes:
      - route: 
          cluster: demo-app-2
      - route: 
          cluster: demo-app-3
  ```
</details> 

---
#### **Example 3 - Enable token validation and API path rewrite**
<details>
  <summary>Click to expand!</summary>

    In addition to example 1, 2:
      * Enable token validation for all my API except **/ping/**
      * Rewrite API Path **/v1/demo-app-1/** to **/demo-app-1/v1/**

  ```yaml
  titanSideCars:
    envoy:
      clusters:
        local-myapp: # reserved keyword
          # Settings of your local application
          port: 8080  
          healthChecks:
            path: /demo-app-1/status
        remote-myapp: # reserved keyword
          # Settings of your mesh sidecar proxy
          port: 9443  
        routes: # register your app routing path
        - match:
            prefix: /demo-app-1/ 
    ingress:
      tokenCheck: true
      routes:
      - match:
          prefix: /ping/
        tokenCheck: false
      - match:
          prefix: /v1/demo-app-1/
        route:
          prefixRewrite: /demo-app-1/v1/
    egress:
      routes:
      - route: 
          cluster: demo-app-2
      - route: 
          cluster: demo-app-3
  ```
</details> 

---
#### **Example 4 - Enable API metrics and authorization check**
<details>
  <summary>Click to expand!</summary>
  
    In addition to example 1, 2, 3:
      * Enable API metrics on some of my APIs
      * Enable authorization check for **/demo-app-1/purge**

  ```yaml
  titanSideCars:
    envoy:
      clusters:
        local-myapp: # reserved keyword
          # Settings of your local application
          port: 8080  
          healthChecks:
            path: /demo-app-1/status
        remote-myapp: # reserved keyword
          # Settings of your mesh sidecar proxy
          port: 9443  
        routes: # register your app routing path
        - match:
            prefix: /demo-app-1/ 
    ingress:
      tokenCheck: true
      routes:
      - match:
          prefix: /ping/
        tokenCheck: false
      - match:
          prefix: /demo-app-1/purge
          method: POST
        metrics:
          name: purge
        accessPolicy:
          oneOf:
          - key: token.sub.scope
            eq: system
          - key: token.sub.scope
            eq: customer 
    egress:
      routes:
      - route: 
          cluster: demo-app-2
      - route: 
          cluster: demo-app-3
  ```
</details> 

---
### Step 4: Setup Service Mesh
---
#### Use helm umbrella chart to buld the service mesh with defined secured communiication between services

<details>
  <summary>Click to expand!</summary>

  1. Import each service's values settings into global settings to build the service mesh network automatically 

  ```yaml
  apiVersion: v2
  name: my-umbrella-chart
  version: 1.0.1
  dependencies:
  - demo-app-1:
    version: 1.0.0
    import-values:
    - child: titanSideCars.envoy.clusters.remote-myapp
      parent: global.titanSideCars.envoy.clusters.demo-app-1 
  - demo-app-2:
    version: 1.0.0
    import-values:
    - child: titanSideCars.envoy.clusters.remote-myapp
      parent: global.titanSideCars.envoy.clusters.demo-app-2 
  - demo-app-3:
    version: 2.0.0
    import-values:
    - child: titanSideCars.envoy.clusters.remote-myapp
      parent: global.titanSideCars.envoy.clusters.demo-app-3 
  ```

  2. Provide good defaults and enviornment specific settings using the global settings of the values.yaml of the umbrella chart  

  ```yaml
  global:
    titanSideCars:
      # provide default values for all services
      logs:
        level: warn
      envoy:
        imageName: envoy-alpine
        imageTag: v1.15.2
        clusters:
          local-myapp: 
            timeout: 61s
          remote-myapp:
            timeout: 62s
      egress:
        port: 9565
  ```
</details>  

---
## Documentaion
### [titanSideCars](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md) - In progress

  | Feature | Description | Config Reference| Examples |
| --- | --- | --- | --- |
| Token Validation  | Enable/configure JWT token validation |  [Ingress level token validation policy](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#tokencheck) <br /> [Per route token validation policy](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#tokencheck-1) | [Examples](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/examples-token-validation.md)  |
| API Metrics | Enable/configure API operation metrics | [Per route metrics config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#perroutemetrics)  |  [Example](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/examples-service-api-metrics.md) |
| Global Ratelimit | Enable/configure global API ratelimiting| [Ratelimit sidecar config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#ratelimit-1) <br /> [OPA sidecar config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#opa-1) <br /> [Per route ratelimit config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#perrouteratelimit)| [Examples](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/examples-global-ratelimiting.md) |
| Access Policy  | Enable/configure API auhorization enforcement   |  [OPA sidecar config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#opa-1) <br /> [Default access policy config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#ingressaccesspolicy) <br /> [Per route access policy config](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/config-reference.md#perrouteaccesspolicy) | [Examples](https://github.com/Broadcom/cloud-tools-titans/wiki/docs/examples-access-policy.md)  |
|   |   |   |   |

---
## Project Creator
* **Anker Tsaur** - *anker.tsaur@broadcom.com*

## Co-Authors
* **Anker Tsaur** - *anker.tsaur@broadcom.com*
* **Ajit Verma** - *ajit.verma@broadcom.com*
* **Tyler Gray** - *tyler.gray@broadcom.com*

