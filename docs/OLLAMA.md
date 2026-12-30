# Ollama models

[Ollama Operator](https://github.com/nekomeowww/ollama-operator) turns a `Model`
resource into a running Ollama server. Only the operator and the model store volume
are deployed: there are no models yet.

| File | Purpose |
| ---- | ------- |
| `apps/ollama-operator.yaml`, `infrastructure/ollama-operator/` | The operator and its CRD |
| `apps/ollama.yaml`, `infrastructure/ollama/` | The model store volume (12Gi), and later the models |
| `docs/examples/ollama-qwen3.yaml` | A qwen3:0.6b model, ready to copy in |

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

## Deploying qwen3

After growing the disks, copy the example and push to `main`:

```bash
cp docs/examples/ollama-qwen3.yaml infrastructure/ollama/qwen3.yaml
```

## Using it

From inside the cluster:

```
http://qwen3.ollama.svc.cluster.local:11434
```

Both Ollama's API (`/api/chat`) and the OpenAI-compatible one (`/v1`) work. There
is no API key, so don't route it through Envoy or the Cloudflare Tunnel without
putting authentication in front.

## Check it

The first start takes a while: it pulls the image, then the model (about 500MB).

```bash
kubectl -n ollama get model,pods,pvc
```

```bash
kubectl -n ollama run curl --rm -it --restart=Never --image=curlimages/curl -- \
  http://qwen3:11434/api/generate -d '{"model":"qwen3:0.6b","prompt":"Say hello","stream":false}'
```

## How it works

- The operator runs one **model-store** pod (`ollama-models-store`) that downloads
  models to the `ollama-models-store-pvc` volume.
- Each `Model` gets its own Deployment that reads from that volume. The volume is
  `ReadWriteOnce`, so model pods are pinned to the store pod's node.

## Adding a model

Copy `docs/examples/ollama-qwen3.yaml` into `infrastructure/ollama/` and change the name, `image`, resources and
the Service selector. All models share one node and the 12Gi volume, so check both
have room.

## Limits

- The operator always runs the latest `ollama/ollama` image; it has no setting to pin it.
- Deleting every `Model` leaves the model-store StatefulSet and Service behind.
  Remove them with `kubectl -n ollama delete statefulset,service ollama-models-store`.
