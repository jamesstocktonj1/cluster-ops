# Tracing with Jaeger

Continues from [MONITORING.md](MONITORING.md) (same namespace, Prometheus scrapes
both pods) and [STORAGE.md](STORAGE.md) (Jaeger stores spans on a Longhorn volume).

## How it works

Jaeger is deployed the way its docs recommend, with the
[OpenTelemetry Operator](https://github.com/open-telemetry/opentelemetry-operator).
A Jaeger v2 binary is an OpenTelemetry Collector with storage and a UI built in, so
both pods are `OpenTelemetryCollector` resources.

```
app pod -> otel-collector :4317/:4318 -> jaeger-collector :4317 -> Jaeger (Badger volume)
                                                                     ^
browser -> Cloudflare Access -> tunnel -> cloudflared -> jaeger-collector-extension :16686 (UI)
```

- [apps/opentelemetry-operator.yaml](../apps/opentelemetry-operator.yaml): the
  operator's Helm chart, in `opentelemetry-operator-system`. It needs cert-manager
  (already here for [Kargo](KARGO.md)) for its webhook certificates.
- [apps/jaeger.yaml](../apps/jaeger.yaml): the two resources in
  [infrastructure/jaeger](../infrastructure/jaeger), deployed to `monitoring`. The
  operator creates their Deployments, Services and ConfigMaps.
- Every Service is `ClusterIP`: no Tailscale, no LoadBalancer. Only the UI gets a
  tunnel route.
- Spans are kept for 72h on a 10Gi volume.

Changing a `config` block and pushing is enough: the operator rolls the pod.

Jaeger's image is pinned in [jaeger.yaml](../infrastructure/jaeger/jaeger.yaml). The
Collector runs the operator's default image, so upgrading the chart upgrades it.

## Sending traces

Point any app in the cluster at the Collector:

```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: http://otel-collector.monitoring.svc.cluster.local:4317
  - name: OTEL_SERVICE_NAME
    value: my-app
```

Use port `4318` for SDKs that speak OTLP over HTTP. Only traces are accepted;
metrics still go through Prometheus scraping.

## The UI through Cloudflare

**Jaeger has no login of its own.** Create the Access application first, so the UI
is never open to the internet.

1. **Zero Trust > Access > Applications**: add a self-hosted application for
   `jaeger.jamesstockton.com` with a policy that allows only your email.
2. In the `stack` tunnel's **Public Hostname** settings (see
   [CLOUDFLARE.md](CLOUDFLARE.md)), add:

| Field     | Value                                      |
| --------- | ------------------------------------------ |
| Subdomain | `jaeger`                                   |
| Domain    | `jamesstockton.com`                        |
| Type      | `HTTP`                                     |
| URL       | `jaeger-collector-extension.monitoring.svc.cluster.local:16686` |

Do not add a route for `otel-collector` or `jaeger-collector`.

## Checking it

```bash
kubectl -n opentelemetry-operator-system get pods
kubectl -n monitoring get opentelemetrycollectors
kubectl -n monitoring get pods -l app.kubernetes.io/managed-by=opentelemetry-operator
```

Send some test traces:

```bash
kubectl -n monitoring run telemetrygen --rm -i --restart=Never \
  --image=ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest -- \
  traces --otlp-endpoint otel-collector:4317 --otlp-insecure --traces 5
```

The UI without Cloudflare, then open http://localhost:16686 and pick the
`telemetrygen` service:

```bash
kubectl -n monitoring port-forward svc/jaeger-collector-extension 16686
```
