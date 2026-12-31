# Ollama models

[Ollama Operator](https://github.com/nekomeowww/ollama-operator) turns a `Model`
resource into a running Ollama server.

| File | Purpose |
| ---- | ------- |
| `apps/ollama-operator.yaml`, `infrastructure/ollama-operator/` | The operator and its CRD |
| `infrastructure/basic-agent/model-store.yaml` | The model store volume (1Gi) |
| `infrastructure/basic-agent/qwen3.yaml` | The qwen3:0.6b model, used by [basic-agent](BASIC-AGENT.md) |
| `infrastructure/basic-agent/network-policy.yaml` | Keeps the model off the internet |

## Before adding a model: grow the workers' system disks

The `ollama/ollama` image is about 3.5GB to download and 5GB unpacked. Together
that is more than half of a 16GB system disk, and the kubelet starts evicting pods
when a disk gets full. The operator does not let you pick the node for its
model-store pod, so give **every worker** a system disk of 32GB or more: resize it
in Proxmox, then reboot one worker at a time. Talos grows its partition on boot.

```bash
talosctl reboot --nodes 10.0.40.31
kubectl get nodes -w                  # wait for Ready before the next one
```

## Using it

From inside the cluster:

```
http://qwen3.basic-agent.svc.cluster.local:11434
```

Both Ollama's API (`/api/chat`) and the OpenAI-compatible one (`/v1`) work. There
is no API key, so don't route it through Envoy or the Cloudflare Tunnel without
putting authentication in front.

## Check it

The first start takes a while: it pulls the image, then the model (about 500MB).

```bash
kubectl -n basic-agent get model,pods,pvc
```

```bash
kubectl -n basic-agent run curl --rm -it --restart=Never --image=curlimages/curl -- \
  http://qwen3:11434/api/generate -d '{"model":"qwen3:0.6b","prompt":"Say hello","stream":false}'
```

## Network access

`network-policy.yaml` limits what the two pods can connect to:

| Pod | May connect to |
| --- | -------------- |
| qwen3 | the model store (11434), and DNS for that one name |
| model store | `registry.ollama.ai` and its download bucket (443), and DNS |

Check that the model pod is cut off. This should fail:

```bash
kubectl -n basic-agent exec deploy/ollama-model-qwen3 -c server -- \
  timeout 5 bash -c '</dev/tcp/1.1.1.1/443' && echo REACHABLE || echo blocked
```

If a model download hangs, look for drops with [Hubble](HUBBLE.md):

```bash
hubble observe --namespace basic-agent --verdict DROPPED --follow
```

Models from anywhere but Ollama's library (`hf.co/...`, a private registry) need
their hosts adding to the store's policy. The store can still look up any DNS name.
These policies cover `basic-agent` only; a model in another namespace needs its own.

## How it works

- The operator runs one **model-store** pod (`ollama-models-store`) that downloads
  models to the `ollama-models-store-pvc` volume.
- Each `Model` gets its own Deployment that reads from that volume. The volume is
  `ReadWriteOnce`, so model pods are pinned to the store pod's node.

## Adding a model

In the same namespace, copy `infrastructure/basic-agent/qwen3.yaml` and change the
name, `image`, resources, the Service selector and the policy's `endpointSelector`
(without a policy the new model has internet access). These models share one node and
the volume. It is 1Gi, which only fits qwen3:0.6b, so grow it first (Longhorn can expand a volume in place). Another namespace gets its own model store:
add a `model-store.yaml` there first, or the operator asks for 100Gi.

## Limits

- The operator always runs the latest `ollama/ollama` image; it has no setting to pin it.
- Deleting every `Model` leaves the model-store StatefulSet and Service behind.
  Remove them with `kubectl -n basic-agent delete statefulset,service ollama-models-store`.
