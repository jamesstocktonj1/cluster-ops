# basic-agent

A LangChain agent running as a WebAssembly component
([wasmchain](https://github.com/jamesstocktonj1/wasmchain) `examples/basic-agent`),
answering with `qwen3:0.6b` served by the [Ollama Operator](OLLAMA.md). Both are in
the `basic-agent` namespace.

```
https tailnet -> apps.<tailnet>.ts.net/basic-agent -> Envoy -> wasmCloud "agent" host -> qwen3:11434
```

## Before merging

1. **Grow every worker's system disk** to 32GB or more
   ([why and how](OLLAMA.md#before-adding-a-model-grow-the-workers-system-disks)).
2. **Check memory.** This adds about 2GB for the wasmCloud `agent` host and about
   1.2GB for the model, on 4GB workers. `kubectl top nodes` shows what is free.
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

## Try it

```bash
curl http://apps.<tailnet>.ts.net/basic-agent
```

The example asks a fixed question ("What's the weather in San Francisco?") and
ignores what you send. It has no weather tool, so the answer is made up.

## If it does not work

```bash
kubectl -n basic-agent get workloaddeployment,model,pods,httproute
```

```bash
kubectl -n wasmcloud logs deploy/hostgroup-agent --tail=50
```

- **`DestinationIpProhibited` in the reply:** the model's address is in a range the
  host refuses. ClusterIPs in private ranges are allowed.
- **Connection errors soon after deploying:** the model is still downloading.
- **The agent host is `Pending`:** no worker has 2GB of memory unrequested.
