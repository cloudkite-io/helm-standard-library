# 1.14.0
* CronJobs: add optional `successfulJobsHistoryLimit`, `failedJobsHistoryLimit` and `startingDeadlineSeconds` on the CronJob, and `ttlSecondsAfterFinished` and `activeDeadlineSeconds` on its Jobs. Each is rendered only when set, `0` included, so existing values render unchanged.

# 1.13.1
* HTTPRoute: default `parentRefs` (from `gateway`) now set `group: gateway.networking.k8s.io` and `kind: Gateway`, matching what the API server stores so ArgoCD stops reporting drift. Explicit `parentRefs` are unchanged.

# 1.13.0
* Add Istio support: `virtualServices` and `destinationRules` maps render `VirtualService` and `DestinationRule` resources (hosts, gateways, http/tcp/tls, trafficPolicy and subsets are passed through).
* Add `apps.<name>.istioSidecar`: renders an Istio `Sidecar` for the app's pods with an inbound idle timeout (`inboundIdleTimeout` or a full `inboundConnectionPool`) and egress defaulting to `*/*`.
* Fix `helm lint` failing on templates that loop over apps, jobs and cronjobs: the `---` separator was glued to the next `apiVersion`. Rendered output is unchanged.

# 1.11.0
* Add KEDA support: a map under `apps.<name>.keda` renders a `ScaledObject` (min/max replicas, polling, cooldown, idle replicas, fallback, HPA behavior and triggers) and an optional `TriggerAuthentication` named after the app. `keda: true` keeps its previous behavior of only dropping `replicas`.

# 1.9.0
* HTTPRoute: Add `gateway` field (`internal`|`external`) to replace verbose `parentRefs` blocks. Defaults to `internal` (traefik-internal-gateway). Explicit `parentRefs` still takes precedence for full customization.
* HTTPRoute: Add `middlewares` list to auto-generate Traefik ExtensionRef filters per rule, replacing repetitive filter blocks in values files.
* HTTPRoute: Add optional `sectionName` field (defaults to `https`) to customize the gateway listener referenced by the route.
* Add `traefikMiddlewares` template to create Traefik Middleware CRDs directly from values (similar to `snippetsFilters` for nginx).

# 0.3.0
* implemented services, ports, readiness probe, volume mounts and resources configuration support at the container level in deployments