# Cluster OPs - Talos HomeLab

The configuration of my self-hosted Talos Linux Kubernetes cluster. Everything is
GitOps: push to `main` and Argo CD applies it.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ACCESS     Cloudflare Tunnel (public)          Tailscale (private)      │
├──────────────────────────────────────────────────────────────────────────┤
│  WORKLOADS  wasmCloud (WebAssembly)       Envoy Gateway (routing)        │
├──────────────────────────────────────────────────────────────────────────┤
│  GITOPS     Argo CD  <──  this repo                                      │
├──────────────────────────────────────────────────────────────────────────┤
│  PLATFORM   Cilium (network, LB)          Longhorn (storage)             │
├──────────────────────────────────────────────────────────────────────────┤
│  KUBERNETES v1.37 - 1 control plane + 4 workers                          │
├──────────────────────────────────────────────────────────────────────────┤
│  OS         Talos Linux - immutable, API-managed, no SSH                 │
├──────────────────────────────────────────────────────────────────────────┤
│  HARDWARE   Proxmox - 2 hosts, 5 VMs                                     │
└──────────────────────────────────────────────────────────────────────────┘
```

## What's running

- **Talos Linux**: the only thing on the VMs. Configured from
  [talos/talconfig.yaml](talos/talconfig.yaml).
- **Cilium**: CNI that replaces kube-proxy, and hands out LAN IPs to
  `LoadBalancer` Services.
- **Argo CD**: watches [apps/](apps/) and deploys everything else.
- **Longhorn**: replicated persistent volumes across the workers.
- **Topology**: the VMs run on two Proxmox hosts joined by a 1G link. Nodes carry
  their host as a zone label, and placement and routing prefer the same host. See
  [docs/TOPOLOGY.md](docs/TOPOLOGY.md).
- **Envoy Gateway**: Gateway API ingress with path-based routing.
- **Cloudflare Tunnel**: public access with no open ports on the router.
- **Tailscale operator**: private access to the cluster, including Argo CD from
  GitHub Actions.
- **wasmCloud v2**: runs WebAssembly components.
- **Prometheus Operator**: metrics, scraping opted-in pods.
- **Grafana**: dashboards over Prometheus, public via the Cloudflare Tunnel.
- **Jaeger**: traces, collected from apps in the cluster by an OpenTelemetry
  Collector, both run by the OpenTelemetry Operator; the UI is public via the
  Cloudflare Tunnel. See
  [docs/JAEGER.md](docs/JAEGER.md).
- **Omada controller**: manages the TP-Link network gear; devices use the LAN, the web UI is also
  behind Cloudflare Access. See
  [docs/OMADA.md](docs/OMADA.md).
- **Norish**: recipe manager (app, Postgres, Valkey, Obscura), Cloudflare-only. See
  [docs/NORISH.md](docs/NORISH.md).
- **Kargo**: promotes versions between environments through Argo CD, with
  cert-manager for its webhooks. See [docs/KARGO.md](docs/KARGO.md).
- **Hugo blog**: static blog site, public via the Cloudflare Tunnel. See
  [docs/HUGO-BLOG.md](docs/HUGO-BLOG.md).

- **Ollama Operator**: runs small LLMs for in-cluster apps. See
  [docs/OLLAMA.md](docs/OLLAMA.md).

- **basic-agent**: a LangChain agent as a WebAssembly component, answering with
  qwen3:0.6b, on its own tailnet name. See [docs/BASIC-AGENT.md](docs/BASIC-AGENT.md).

More detail for each is in [docs/](docs/).
