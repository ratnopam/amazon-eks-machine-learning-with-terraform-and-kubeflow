# Plan: native TorchNeuron vLLM inference on Trainium2 (trn2) on EKS

Status: **proposal**. Nothing below is implemented yet. Work happens on the
`trn2-torchneuron` branch.

## 1. Goal and scope

Add Trainium2 inference examples that use the **native TorchNeuron** stack:

- vLLM 0.29 with the `vllm-neuron` plugin, on PyTorch's native `neuron` device;
- built from the Neuron SDK 2.33 DLC
  `public.ecr.aws/neuron/pytorch-inference-vllm-neuronx:0.29.0.1.2.0-neuronx-py314-sdk2.33.0-ubuntu26.04`;
- with no NxD Inference, `torch-neuronx` or PyTorch-XLA.

The existing inf2/trn1 examples stay as they are.

The design has already been validated outside EKS, in
[aws-deep-learning-ami-ubuntu-dcv-desktop](https://github.com/aws-samples/aws-deep-learning-ami-ubuntu-dcv-desktop),
`gen-ai-inference-testing/docs/neuron/README.md`. That validation includes Qwen3 8B, 14B and 32B served on
trn2.48xlarge. This plan carries that design over to Kubernetes.

In scope:

1. Karpenter and the Neuron device plugin, for trn2;
2. serving containers;
3. examples and notebooks;
4. docs.

Later phases: trn3, and P5 side-by-side baselines (section 9). Training is out of scope.

## 2. Two stacks, side by side

| | **legacy** (unchanged) | **native** (new) |
|---|---|---|
| Software | vLLM 0.16, `vllm-neuron` 0.5.3 on NxD Inference, SDK 2.31.1 | vLLM 0.29, `vllm-neuron` on TorchNeuron, SDK 2.33 |
| Hardware | inf2, trn1 (also runs on trn2) | **trn2, trn3 only** |
| Examples | every existing `*-neuron` example | new `*-torchneuron` examples |

The native stack does not run on inf2 or trn1. If the existing examples were replaced, inf2/trn1 users would lose
them. So the native stack is **added next to** the legacy one, not swapped in.

## 3. Repository structure

### Naming rule: the suffix `-torchneuron`

The new containers and examples all use the suffix `-torchneuron`. The suffix names the stack, not the instance,
because the same image and example serve trn2 and trn3. The legacy `-neuron` names keep their meaning.

The suffix also keeps the existing image-update `sed` globs in `containers/*neuron*/build_tools/build_and_push.sh`
from touching new examples:

- `-vllm-neuron` does not match `-vllm-torchneuron`;
- `-neuron` does not match `torchneuron`;
- `.*-neuron/triton_server.yaml` does not match `torchneuron/triton_server.yaml`.

### New paths

```
charts/karpenter-components/templates/
  node-pool.yaml                    + NodePool "torchneuron"  (trn2.48xlarge; trn3.48xlarge later)
  node-class.yaml                   + EC2NodeClass "torchneuron" (RAID0 NVMe, capacityReservationSelectorTerms)
charts/karpenter-components/values.yaml
                                    + torchneuron: { capacity_types, cr: { ids, tags } }

containers/
  ray-torchneuron-vllm/             Ray Serve on the SDK 2.33 vLLM DLC  (Dockerfile, build_tools/)
  tritonserver-torchneuron-vllm/    Triton + vllm_backend on the SDK 2.33 vLLM DLC (phase 3)

charts/machine-learning/model-prep/
  neuron-precompile/                Job: compile once into the shared cache before serving (section 6)

examples/inference/
  rayserve/meta-llama3-8b-vllm-torchneuron/      parity with the inf2 example, same model
  rayserve/qwen3-32b-vllm-torchneuron/           parity with the GPU qwen3-32B-vllm example (P5 later)
  vllm-openai/qwen3-32b-torchneuron/             plain `vllm serve` on the generic-server chart: first smoke test
  triton-inference-server/vllm_backend/llama3-8b-instruct-torchneuron/   (phase 3)
  each with: values YAML, precompile values, README.md, serve.ipynb

eks-cluster/tests/test-torchneuron.yaml          trn2 smoke pod: neuron-ls, LNC, device-plugin env, eager matmul
docs/trn2-torchneuron/
  PLAN.md                                        this file
  README.md                                      the stack on EKS (adapted from the desktop design doc)
```

### Changed paths

| Path | Change |
|---|---|
| `charts/karpenter-components/templates/node-pool.yaml` | Remove `trn2.48xlarge` from the legacy `neuron` pool, so trn2 nodes come from `torchneuron` only |
| `eks-cluster/terraform/aws-eks-cluster-and-nodegroup/variables.tf` | Add `karpenter_cr_torchneuron_ids`, `karpenter_cr_torchneuron_tags` and `karpenter_torchneuron_capacity_types` (default `["reserved","on-demand"]`) |
| `eks-cluster/terraform/aws-eks-cluster-and-nodegroup/main.tf` | Pass those variables to the `karpenter_components` release. The `reservedCapacity` gate and the capacity-reservation IAM already exist, under `karpenter_cr_enabled`. Bump `neuron-helm-chart` to the release matching SDK 2.33, if needed |
| `examples/inference/README.md` | Add a **Stack** column (legacy / native) and rows for the new examples |
| `README.md` | Document trn2 Capacity Blocks for the `torchneuron` pool, following the existing cudaefa section |

The legacy `patches/` and `patch/` directories under `containers/*neuron*` are not applied by any Dockerfile.
Removing them is a separate cleanup, not part of this work.

## 4. Karpenter: the `torchneuron` NodePool

Today only the `cudaefa` pool can consume a capacity reservation. trn2.48xlarge is sold through Capacity Blocks
(there is no regular On-Demand option in most Regions), so the trn2 pool needs reservation support.

- **NodePool `torchneuron`:**
  - `node.kubernetes.io/instance-type In [trn2.48xlarge]`
  - `karpenter.sh/capacity-type In {{ capacity_types }}`
  - taint `aws.amazon.com/neuron=true:NoSchedule`, same as the legacy pool, so existing tolerations work
  - disruption `WhenEmpty`
  - Consider a longer `consolidateAfter`: an empty node that is reclaimed loses its local cache, and inside a
    Capacity Block it can be relaunched.
- **EC2NodeClass `torchneuron`:**
  - `amiSelectorTerms: alias al2023@latest`. This resolves to the Neuron AMI; verify that its driver supports
    runtime 2.33.
  - subnets tagged `karpenter.sh/discovery/neuron`, so the existing `neuron_az` variable selects the AZ.
  - `instanceStorePolicy: RAID0`, putting trn2's local NVMe behind kubelet and containerd for images and the local
    cache.
  - `capacityReservationSelectorTerms` from `cr.torchneuron.ids` or `.tags`.
  - a root volume large enough for the 2.33 DLC image.
- **Capacity Blocks:**
  - `neuron_az` must equal the block's AZ, or Karpenter cannot place the node.
  - Karpenter labels reserved nodes `karpenter.sh/capacity-type=reserved`.
  - EC2 reclaims the node at the block's end time.

## 5. Containers

`ray-torchneuron-vllm`:

- **Base image:** `FROM` the SDK 2.33 vLLM DLC, then install Ray Serve on top.
- **Python version risk:** the DLC is Python 3.14 and the Ray base images are 3.12. Confirm a Ray 2.5x wheel for
  3.14 exists before committing to this layout.
- **Fallback:** if there is no 3.14 Ray wheel, use the plain `vllm serve` example (section 7) for trn2 until there
  is one.

Rules carried over from the validated design:

| Rule | Why |
|---|---|
| `PJRT_DEVICE` unset | `NEURON` selects the deprecated XLA route |
| do not install `torch-neuronx` | the plugin ships its own TorchNeuron compile components |
| `VLLM_NEURON_BACKEND=neuron_native` | the precompile cache activates only when it is set explicitly |
| `NEURON_LOGICAL_NC_CONFIG=2` | the trn2 default: 4 logical cores per device, 64 per instance |
| `NEURON_SKIP_EFA_AFFINITY=1` | without it every TP worker dies with "No EFA device found" in a container; revisit for multi-node |
| `NKI_COMPILE_CACHE_URL` under the cache root | otherwise a warm start that compiles a new shape fails with `NCC_EVRF059` |
| buckets in `additional-config.neuron_config` | no dynamic shapes: every (prefill, batch) bucket is a separate compile |
| no `NEURON_RT_VISIBLE_CORES` | the plugin rejects it under the multiprocess executor; it wants `NEURON_VISIBLE_DEVICES` (logical ids) |

Drop these legacy settings from native examples: `NEURON_CC_FLAGS=--model-type transformer ...`,
`NEURON_COMPILED_ARTIFACTS`, `VLLM_NEURON_FRAMEWORK`, and `override_neuron_config`.

**First thing to verify on a trn2 node.** Check which environment variables the Neuron device plugin injects into
a pod that requests `aws.amazon.com/neuron`. If it injects `NEURON_RT_VISIBLE_CORES`, the plugin will refuse to
start. The entrypoint would then have to translate it into `NEURON_VISIBLE_DEVICES`, relative to the devices the
pod was given. `eks-cluster/tests/test-torchneuron.yaml` exists to answer this before any example is written.

## 6. Compile cache on Kubernetes

The first start of a configuration compiles. A later start with identical settings is warm. Three caches must
persist together:

1. the NEFF cache;
2. the precompile package;
3. the NKI kernel cache.

On the desktop, replicas sharing one cache start **one after another**, because later replicas rewrite the same
package files. On EKS a Deployment or RayService starts all its replicas at once.

Plan:

- a `neuron-precompile` Job runs the same image and engine config with one replica, writing to
  `/fsx/neuron-cache/<model>/<stack>-tp<N>-len<L>/`, and exits once the server reports healthy;
- serving replicas mount that path and start warm;
- examples document "run precompile, then install the server".

Open question: are concurrent warm *reads* of the cache safe? The runtime warns that a rank-less package
"can stop with an error on a process group name". If concurrent warm starts fail, fall back to per-replica cache
copies, made by an init container that copies from FSx to local NVMe.

## 7. Examples

trn2.48xlarge has 16 devices × 4 logical cores = 64 logical cores, and 96 GiB HBM per device.
`TENSOR_PARALLEL_SIZE` counts logical cores.

| Example | Model | TP | Pod request | Replicas per node | Purpose |
|---|---|---|---|---|---|
| `vllm-openai/qwen3-32b-torchneuron` | Qwen3-32B | 8 | `aws.amazon.com/neuron: 2` | 8 | Closest to the validated path. First thing to run. |
| `rayserve/qwen3-32b-vllm-torchneuron` | Qwen3-32B | 8 | `neuron: 2` | 8 | Same model as the GPU `qwen3-32B-vllm` example, for P5 comparison |
| `rayserve/meta-llama3-8b-vllm-torchneuron` | Llama-3-8B-Instruct | 4 | `neuron: 1` | 16 | Same model as the inf2 example |
| `triton.../llama3-8b-instruct-torchneuron` | Llama-3-8B-Instruct | 4 | `neuron: 1` | 16 | Phase 3. Depends on Triton r26.x `vllm_backend` working with vLLM 0.29 on Python 3.14 |

Not converted:

- **Mistral-7B:** not an architecture the plugin implements. The plugin covers Llama 3, Qwen3, Qwen3-VL,
  Qwen3-ASR and GPT-OSS.
- **DeepSeek-R1-Distill-Llama-8B:** Llama architecture, so likely to work. A candidate after the first wave.
- **Python-backend encoders** (reranker, xlm-roberta): they use `torch_xla` in `encoder_base.py`. No native vLLM
  path exists for them, so they stay on inf2.
- **DJL transformers-neuronx:** deprecated; left as is.

Each example gets:

- its values YAML;
- precompile values;
- a `serve.ipynb` that waits for readiness and makes OpenAI-API calls;
- a README with expected compile time, warm-start time and sizing notes, but no measured performance numbers.

A load-test Job adapted from the desktop's `bench/` (`vllm bench serve`) can follow once the examples are stable.

## 8. Test sequence

Before the Capacity Block starts:

1. Implement and render-test the Karpenter changes with `helm template`.
2. Create the cluster with `neuron_az` set to the block's AZ and the reservation passed in.
3. Build and push `ray-torchneuron-vllm`. A trn2 is not needed: build on the ML-Ops desktop.
4. Stage model weights to FSx with the `hf-snapshot` chart.

During the block:

1. Smoke pod (`test-torchneuron.yaml`):
   - the node launches as `capacity-type=reserved`;
   - `neuron-ls` shows 16 devices with LNC 2;
   - capture the device-plugin environment;
   - an eager `torch.ones(..., device="neuron")` succeeds.
2. `vllm-openai/qwen3-32b-torchneuron`: one replica, then precompile, then 8 replicas warm.
3. RayService examples.
4. Triton (phase 3).
5. Copy caches and logs to S3 before the block ends. EC2 reclaims the node at the end time.

## 9. Later phases

- **trn3:**
  - add `trn3.48xlarge` to the `torchneuron` pool;
  - verify LNC and logical cores per device, re-derive TP for its HBM size, and test MXFP8;
  - compile caches are not portable between trn2 and trn3.
- **P5:**
  - already in the `cudaefa` pool, which supports capacity reservations;
  - run `qwen3-32B-vllm` on P5 next to `qwen3-32b-vllm-torchneuron`, with the same model, lengths and client.

## 10. Open questions

1. Does the device plugin inject `NEURON_RT_VISIBLE_CORES`? (section 5)
2. Is there a Ray wheel for Python 3.14? (section 5)
3. Does the AL2023 Neuron AMI's driver support runtime 2.33?
4. Are concurrent warm starts from a shared cache safe? (section 6)
5. Should pods request whole devices (`aws.amazon.com/neuron`) or cores (`aws.amazon.com/neuroncore`)? Requesting
   cores would allow TP2 for 8B models.
