# Hubble

Hubble is Cilium's flow observability. Every Cilium agent already sees each packet
it forwards; with Hubble on, it records those as flows (source and destination
workload, port, verdict, DNS name, drop reason). Use it to see where traffic is
going, what is calling the internet, and what is being dropped.

```
cilium agent (each node) --flows--> hubble-relay --> hubble-ui  (LAN: http://10.0.40.206)
        |                                       \--> hubble CLI (port-forward)
        \--metrics :9965--> Prometheus --> Grafana "Hubble" dashboard
```

## Files

```
infrastructure/cilium/values.yaml               hubble: relay, ui, TLS, metrics, dashboard
infrastructure/cilium/config/hubble-ui-lb.yaml  LAN Service for the UI, pinned to 10.0.40.206
infrastructure/monitoring/config/hubble.yaml    ServiceMonitor for the agents' flow metrics
```

- **TLS:** relay talks to the agents over mTLS. Certificates come from a certgen
  CronJob (`hubble.tls.auto.method: cronJob`), not Helm, because Helm would generate
  new ones on every Argo CD render and the app would never be in sync.
- **Metrics:** scraped by our own ServiceMonitor in the monitoring app, not the
  chart's, so the Cilium app never fails to render when the Prometheus CRDs are
  missing (fresh bootstrap). Flow metrics carry `workload-name` context labels.
- **UI access:** LAN only. The UI has no login, so do not put it behind the
  Cloudflare Tunnel.

## Roll out

Merge to `main`. Argo CD syncs `cilium` (relay, UI, certgen Job) and `cilium-config`
(LAN Service). The agents only pick up the new config after a restart:

```bash
kubectl -n kube-system rollout restart ds/cilium
```

```bash
kubectl -n kube-system rollout status ds/cilium
```

## Check

```bash
kubectl -n kube-system get pods -l 'k8s-app in (hubble-relay,hubble-ui)'
```

```bash
kubectl -n kube-system get svc hubble-ui-lan   # EXTERNAL-IP 10.0.40.206
```

```bash
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status | grep -i hubble
```

Then open <http://10.0.40.206>, pick a namespace, and the service map fills in
as traffic flows. In Grafana, look for the **Hubble** dashboard; in Prometheus,
`hubble_flows_processed_total` should have one series set per node.

## CLI

For filtering beyond what the UI offers, install the `hubble` CLI locally and
port-forward to relay:

```bash
kubectl -n kube-system port-forward svc/hubble-relay 4245:80
```

```bash
hubble observe --namespace pihole --follow          # everything in a namespace
```

```bash
hubble observe --verdict DROPPED --follow           # what is being dropped, and why
```

```bash
hubble observe --to-identity world --last 100       # what is leaving the cluster
```

## Troubleshooting

- **UI says "Unable to connect to Hubble Relay"**: relay not ready yet, usually
  because the certgen Job has not run. `kubectl -n kube-system get jobs,secrets |
  grep hubble` should show the Job complete and `hubble-relay-client-certs` /
  `hubble-server-certs` present.
- **No flows at all**: the agents were not restarted after the change; see Roll out.
