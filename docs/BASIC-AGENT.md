# basic-agent

A LangChain agent running as a WebAssembly component
([wasmchain](https://github.com/jamesstocktonj1/wasmchain) `examples/basic-agent`),
answering with `qwen3:0.6b` served by the [Ollama Operator](OLLAMA.md). Both are in
the `basic-agent` namespace.

```
tailnet device -> http://basic-agent -> Tailscale proxy -> wasmCloud host -> qwen3:11434
```

## Before merging

1. **Grow every worker's system disk** to 32GB or more
   ([why and how](OLLAMA.md#before-adding-a-model-grow-the-workers-system-disks)).
2. **Check memory.** The wasmCloud host running the agent uses about 2GB and the
   model about 1.2GB, on 4GB workers. `kubectl top nodes` shows what is free.
3. **Create the pull secret.** The component image is private. Use a GitHub token
   with only `read:packages`:

```bash
kubectl create namespace basic-agent
```

```bash
read -p "GitHub user: " GH_USER; read -s -p "Token: " GH_TOKEN; echo
kubectl -n basic-agent create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username="$GH_USER" --docker-password="$GH_TOKEN"
unset GH_USER GH_TOKEN
```

## Merging upgrades wasmCloud

The component needs `wasmcloud:nats@0.1.4`, which the 2.12.0 release does not
have, so `apps/wasmcloud.yaml` moves to 2.14.1. That restarts the existing hosts
and `helloworld` with them.

## Shared hosts

The agent runs on the `default` host group alongside `helloworld` and any other
workload. Both hosts have a 2560Mi limit, since the agent can be placed on either,
and they request only 1Gi. A host using 2GB is therefore above its request, and may
be evicted first if its node runs short of memory, taking all its workloads with it.

## Try it

```bash
curl http://basic-agent/
```

It is on the tailnet only: it has no route on the Envoy gateway, which the Cloudflare
Tunnel can reach. It has no authentication of its own, so don't add a tunnel
hostname for it.

wasmCloud routes by the `Host` header, so only the name `basic-agent` works (this
needs MagicDNS). The full `basic-agent.<tailnet>.ts.net` name returns 404 until you
add it as `host-aliases` in `infrastructure/basic-agent/agent.yaml`.

The example asks a fixed question ("What's the weather in San Francisco?") and
ignores what you send. It has no weather tool, so the answer is made up.

## If it does not work

```bash
kubectl -n basic-agent get workloaddeployment,model,pods,httproute
```

```bash
kubectl -n wasmcloud logs deploy/hostgroup-default --tail=50
```

- **`DestinationIpProhibited` in the reply:** the model's address is in a range the
  host refuses. ClusterIPs in private ranges are allowed.
- **Connection errors soon after deploying:** the model is still downloading.
- **A host is `Pending`:** no worker has 1GB of memory unrequested.
