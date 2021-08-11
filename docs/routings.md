## IngressRoute

```yaml
# parent: titanSideCars.ingress.routes[]

  # route definition
  match:            RouteMatch


  route:            RoutingAction
```

### match
([RouteMatch](#routematch), required) Route matching parameters. 


### route
([RoutingAction](#routingaction), optional) Specifies routing destination for matching requests. If un-specified, matching requests are routed to  `local-myapp`

---

## RoutingAction

```yaml
# parents:
  # titanSideCars.ingress.routes[].route
  # titanSideCars.egress.routes[].route

    cluster: string
    prefixRewrite: string
```

### cluster
(string, required) Cluster name to route the request to

### prefixRewrite
(string, optional) 

**TODO - INCOMPLETE**


---




---






---

## CircuitBreakers

```yaml
    maxConnections:     integer
    maxRequests:        integer
    maxPendingRequests: integer
    maxRetries:         integer
```

### maxConnections
(integer, default 1024) Specifies the maximum number of connections that envoy will make to upstream cluster. In practice, this is more applicable to HTTP/1.1 than HTTP/2

### maxRequests
(integer, default 1024) Specifies the maximum number of parallel outstanding requests to an upstream cluster. In practice, this is more applicable to HTTP/2 than HTTP/1.1.

### maxPendingRequests
(integer, default 1024) Specifies the maximum number of requests that will be queued while waiting for a connection. In practice, this is more applicable to HTTP/1.1 than HTTP/2.

### maxRetries
(integer, default 3) Specifies the maximum number of parallel retries allowed to an upstream cluster.

---

## HealthChecks

```yaml
  path:                 string
  interval:             duration
  timeout:              duration
  healthyThreshold:     string
  unhealthyThreahold:   string
```

### path
(string) 

### interval
(duration)

### timeout
(duration)

### healthyThreshold
(integer)

### unhealthyThreahold
(integer)

---

## HttpOptions
```yaml
  maxConcurrentStreams: integer
```
### maxConcurrentStreams
(integer)

---