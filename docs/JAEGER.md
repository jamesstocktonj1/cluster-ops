# Tracing with Jaeger

Continues from [MONITORING.md](MONITORING.md) (same namespace, Prometheus scrapes
both pods) and [STORAGE.md](STORAGE.md) (Jaeger stores spans on a Longhorn volume).

## How it works

```
app pod -> otel-collector :4317/:4318 -> jaeger-otlp :4317 -> Jaeger (Badger volume)
                                                                 ^
browser -> Cloudflare Access -> tunnel -> cloudflared -> jaeger :16686 (UI)
```

- [apps/jaeger.yaml](../apps/jaeger.yaml): one Argo CD app for
  [infrastructure/jaeger](../infrastructure/jaeger), deployed to `monitoring`.
- The Collector and the ingest Service are `ClusterIP` only: no Tailscale, no
  LoadBalancer, no tunnel route. Only the UI is published.
- Spans are kept for 72h on a 10Gi volume.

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
| URL       | `jaeger.monitoring.svc.cluster.local:16686` |

Do not add a route for `otel-collector` or `jaeger-otlp`.

## Checking it

```bash
kubectl -n monitoring get pods -l 'app in (jaeger, otel-collector)'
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
kubectl -n monitoring port-forward svc/jaeger 16686
```

## Changing the config

The config files are in ConfigMaps and are only read at startup. After a change
has synced:

```bash
kubectl -n monitoring rollout restart deploy/jaeger deploy/otel-collector
```
