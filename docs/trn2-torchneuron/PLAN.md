# Plan: native TorchNeuron vLLM inference on Trainium2 (trn2) on EKS

**Status:** section 4, the `neuron` NodePool capacity-reservation support, is implemented. Everything else is a
proposal. Work happens on the `trn2-torchneuron` branch.

## 1. Goal and scope

Add Trainium2 inference that uses the **native TorchNeuron** stack:

- vLLM 0.29 with the `vllm-neuron` plugin, on PyTorch's native `neuron` device;
- built from the Neuron SDK 2.33 DLC
  `public.ecr.aws/neuron/pytorch-inference-vllm-neuronx:0.29.0.1.2.0-neuronx-py314-sdk2.33.0-ubuntu26.04`;
- with no NxD Inference, `torch-neuronx` or PyTorch-XLA.

The existing inf2/trn1 path keeps working unchanged.

The design has already been validated outside EKS, in
[aws-deep-learning-ami-ubuntu-dcv-desktop](https://github.com/aws-samples/aws-deep-learning-ami-ubuntu-dcv-desktop),
`gen-ai-inference-testing/docs/neuron/README.md`. That validation includes Qwen3 8B, 14B and 32B served on
trn2.48xlarge. This plan carries that design over to Kubernetes.

The guiding rule is **one of everything, except what really differs.** The two stacks differ in:

1. the base image;
2. the engine settings;
3. sizing.

They share everything else:

- the NodePool and AMI;
- the serving charts;
- the client, notebooks and READMEs;
- the cache layout.

Later phases: trn3, and P5 side-by-side baselines (section 9). Training is out of scope.

## 2. Two stacks, one platform

| | **legacy** | **native** |
|---|---|---|
| Software | vLLM 0.16, `vllm-neuron` 0.5.3 on NxD Inference, SDK 2.31.1 (the last legacy DLC) | vLLM 0.29, `vllm-neuron` on TorchNeuron, SDK 2.33 |
| Hardware | inf2, trn1 (also runs on trn2) | **trn2, trn3 only** |
| Models | Llama, Mistral, Qwen2/3 and more; encoders via the Triton python backend | Llama 3, Qwen3, Qwen3-VL, Qwen3-ASR, GPT-OSS |

Why legacy stays:

- it is the **only** stack on inf2/trn1, which are on-demand and widely available;
- it is the only stack for Mistral and the encoder models;
- it is frozen at SDK 2.31.1 anyway.

Its example files and Dockerfiles stay byte-for-byte unchanged. The native stack arrives as new files next to
them.

## 3. Repository layout

### Principles

- **NodePool:** one `neuron` pool for every Neuron instance (section 4).
- **Containers:** one directory per serving framework, with the stack chosen at build time. The image records its
  stack and applies that stack's defaults itself (section 5).
- **Examples:** one directory per model. Each hardware target is a values file in that directory, and the README
  and `serve.ipynb` are shared. Both stacks expose the same OpenAI-compatible API, so the client side is
  identical.
- **Compile cache:** one precompile Job and one cache layout for both stacks (section 6).

### Files

```
charts/karpenter-components/          neuron NodePool/EC2NodeClass: capacity reservations   [done]
eks-cluster/terraform/.../            karpenter_cr_neuron_ids | _tags | _capacity_types       [done]

containers/ray-pytorch-neuronx-vllm/
  Dockerfile                          legacy, unchanged
  Dockerfile.native                   FROM the SDK 2.33 vLLM DLC + Ray Serve
  resources/neuron-entrypoint.sh      shared: reads /opt/program/neuron-stack, applies native defaults
  build_tools/set_env.sh, build_and_push.sh
                                      NEURON_VLLM_STACK=legacy|native|both (default both); the tag
                                      carries the SDK and vLLM versions; the sed also updates
                                      *-trn2.yaml files
containers/tritonserver-neuronx-vllm/
  Dockerfile                          already FROM ${BASE_IMAGE}: native = same file, 2.33 DLC (phase 3)

charts/machine-learning/model-prep/neuron-precompile/
                                      Job: compile once into the shared cache (section 6)

examples/inference/rayserve/meta-llama3-8b-vllm-neuron/
  rayservice.yaml                     inf2, unchanged
  rayservice-trn2.yaml                trn2 native                                            [new]
  README.md, serve.ipynb              shared; the notebook takes TARGET=inf2|trn2            [updated]
examples/inference/rayserve/qwen3-32B-vllm/
  rayservice.yaml                     GPU, unchanged
  rayservice-trn2.yaml                trn2 native: same model as GPU, for the P5 comparison  [new]
examples/inference/vllm-openai/qwen3-32b/
  values-trn2.yaml                    plain `vllm serve` on the generic-server chart: first
                                      smoke test, closest to the validated path              [new]
examples/inference/triton-inference-server/vllm_backend/llama3-8b-instruct-neuron/
  triton_server-trn2.yaml             phase 3                                                [new]

eks-cluster/tests/test-neuron-trn2.yaml
                                      smoke pod: neuron-ls, LNC, device-plugin environment, eager op
docs/trn2-torchneuron/PLAN.md         this file
docs/trn2-torchneuron/README.md       the native stack on EKS (adapted from the desktop design doc)
```

`examples/inference/README.md` gets a **Stack** column (legacy / native) and a row for each trn2 file.

**Build scripts.** The `sed` in `build_and_push.sh` rewrites only files named exactly `rayservice.yaml` and
`triton_server.yaml`. The native build has to target the `*-trn2.yaml` files, so `build_and_push.sh` gets a small
change.

## 4. Karpenter: the existing `neuron` NodePool [done]

This follows the same pattern as `cudaefa`:

- `cr.neuron.ids` / `cr.neuron.tags` add `capacityReservationSelectorTerms` to the `neuron` EC2NodeClass;
- `cr.neuron.capacity_types` (default `["reserved","on-demand"]`) replaces the pool's single capacity type.

Instance types the reservation covers (trn2) launch into it, and inf2/trn1 still launch on-demand. All of this
applies only when a Neuron reservation is configured. With none, the chart renders byte-identically to before,
including when `cr` is enabled for cudaefa alone.

Terraform variables:

- `karpenter_cr_neuron_ids`
- `karpenter_cr_neuron_tags`
- `karpenter_cr_neuron_capacity_types`

The `reservedCapacity` feature gate and the IAM for `capacity-reservation/*` already exist under
`karpenter_cr_enabled`. `neuron_az` must be the reservation's AZ.

Accepted trade-offs of one pool:

- **Shared disruption policy.** The pool removes empty nodes after `consolidateAfter`. For a prepaid node,
  reclaiming saves nothing and costs a relaunch, an image pull and a cache rebuild. Raise
  `karpenter_consolidate_after` while a block is active.
- **Shared limits and root volume size.**

Possible later additions:

- `instanceStorePolicy: RAID0` for the local NVMe on trn2 and trn1. It would also change trn1 nodes, so it stays
  out until the per-replica cache fallback (section 6) needs it.
- `trn3.48xlarge` in the instance list (section 9).

## 5. Containers and stack defaults

### `ray-pytorch-neuronx-vllm/Dockerfile.native`

- **Base image:** `FROM` the SDK 2.33 vLLM DLC, then install Ray Serve on top.
- **Python version risk:** the DLC is Python 3.14 and the Ray base images are 3.12. Confirm a Ray wheel for 3.14
  exists first.
- **Fallback:** if there is no 3.14 Ray wheel, use the generic-server `vllm serve` example (section 7) for trn2
  until there is one.
- **Later:** rebuild the legacy image from the legacy DLC plus Ray, so both stacks share one Dockerfile that
  differs only in `BASE_IMAGE`. That changes the legacy image and needs an inf2 re-test, so it is deferred.

### The shared entrypoint

`neuron-entrypoint.sh` carries the stack defaults, so examples set only the model, TP, lengths and batch size.
The defaults below are proven on the desktop:

| Native default | Why |
|---|---|
| `PJRT_DEVICE` unset | `NEURON` selects the deprecated XLA route |
| no `torch-neuronx` in the image | the plugin ships its own TorchNeuron compile components |
| `VLLM_NEURON_BACKEND=neuron_native` | the precompile cache activates only when it is set explicitly |
| `NEURON_LOGICAL_NC_CONFIG=2` | the trn2 default: 4 logical cores per device, 64 per instance |
| `NEURON_SKIP_EFA_AFFINITY=1` | without it every TP worker dies with "No EFA device found" in a container; revisit for multi-node |
| `NKI_COMPILE_CACHE_URL` under the cache root | otherwise a warm start that compiles a new shape fails with `NCC_EVRF059` |
| buckets generated into `additional-config.neuron_config` | no dynamic shapes: every (prefill, batch) bucket is a separate compile |
| no `NEURON_RT_VISIBLE_CORES` | the plugin rejects it under the multiprocess executor; it wants `NEURON_VISIBLE_DEVICES` (logical ids) |

Native files do not use the legacy-only settings `NEURON_CC_FLAGS=--model-type transformer ...`,
`NEURON_COMPILED_ARTIFACTS`, `VLLM_NEURON_FRAMEWORK` or `override_neuron_config`.

**First thing to verify on a trn2 node.** Check which environment variables the Neuron device plugin injects into
a pod that requests `aws.amazon.com/neuron`. If it injects `NEURON_RT_VISIBLE_CORES`, the entrypoint must
translate it into `NEURON_VISIBLE_DEVICES`, relative to the devices the pod was given. `test-neuron-trn2.yaml`
answers this before any example is written.

## 6. Compile cache, one layout for both stacks

Cache layout: `/fsx/neuron-cache/<model>/<stack>-sdk<ver>-tp<N>-len<L>/`.

- **native:** `VLLM_CACHE_ROOT` and `NKI_COMPILE_CACHE_URL`. The NEFF cache, precompile package and NKI cache
  persist together.
- **legacy:** `NEURON_COMPILED_ARTIFACTS`. That is the existing mechanism, pointed at the same layout.

On the desktop, replicas sharing one native cache start **one after another**, because later replicas rewrite the
same package files. A RayService or Deployment starts all its replicas at once.

Plan:

- the `neuron-precompile` Job runs the example's image and engine config with one replica, writes the cache, and
  exits once the server reports healthy;
- serving replicas then start warm;
- examples document "precompile, then install".

The legacy path gains a compile-once step too.

Open question: are concurrent warm *reads* safe? The runtime warns that a rank-less package "can stop with an
error on a process group name". If concurrent warm starts fail, fall back to per-replica copies, made by an init
container that copies from FSx to local disk.

## 7. Examples

trn2.48xlarge has 16 devices × 4 logical cores = 64 logical cores, and 96 GiB HBM per device.
`TENSOR_PARALLEL_SIZE` counts logical cores.

| File | Model | TP | Pod request | Replicas per node | Purpose |
|---|---|---|---|---|---|
| `vllm-openai/qwen3-32b/values-trn2.yaml` | Qwen3-32B | 8 | `aws.amazon.com/neuron: 2` | 8 | First run; closest to the validated path |
| `rayserve/qwen3-32B-vllm/rayservice-trn2.yaml` | Qwen3-32B | 8 | `neuron: 2` | 8 | Same model and client as the GPU file, for the P5 comparison |
| `rayserve/meta-llama3-8b-vllm-neuron/rayservice-trn2.yaml` | Llama-3-8B-Instruct | 4 | `neuron: 1` | 16 | Same model as the inf2 file |
| `triton.../llama3-8b-instruct-neuron/triton_server-trn2.yaml` | Llama-3-8B-Instruct | 4 | `neuron: 1` | 16 | Phase 3. Depends on Triton r26.x `vllm_backend` working with vLLM 0.29 on Python 3.14 |

Models that stay on inf2/trn1 only:

- **Mistral-7B:** not an architecture the plugin implements.
- **Encoder models** (reranker, xlm-roberta, via `torch_xla` in `encoder_base.py`): no native path exists.
- **DJL transformers-neuronx:** deprecated.

DeepSeek-R1-Distill-Llama-8B uses the Llama architecture, so it is a candidate for a second wave.

Each shared README gives expected compile and warm-start times and sizing notes per target. It contains no
measured performance numbers. A load-test Job adapted from the desktop's `bench/` (`vllm bench serve`) follows
once the examples are stable.

## 8. Test sequence

Before the Capacity Block starts:

1. Create the cluster with `neuron_az` set to the block's AZ, `karpenter_cr_enabled=true` and
   `karpenter_cr_neuron_ids`.
2. Build and push `Dockerfile.native`. A trn2 is not needed: build on the ML-Ops desktop.
3. Stage model weights to FSx with `hf-snapshot`.

During the block:

1. Smoke pod (`test-neuron-trn2.yaml`):
   - the node launches as `capacity-type=reserved`;
   - `neuron-ls` shows 16 devices with LNC 2;
   - capture the device-plugin environment;
   - an eager `torch.ones(..., device="neuron")` succeeds.
2. `vllm-openai/qwen3-32b`: one replica, then precompile, then 8 replicas warm.
3. RayService trn2 files.
4. Triton (phase 3).
5. Optional: run a legacy example on the same trn2 node, to confirm both stacks coexist.
6. Copy caches and logs to S3 before the block ends. EC2 reclaims the node at the end time.

Once trn2 works, re-test one legacy example on an on-demand inf2 node to confirm the shared pool and entrypoint
changes did not affect legacy.

## 9. Later phases

- **trn3:**
  - add `trn3.48xlarge` to the `neuron` pool, and add `rayservice-trn3.yaml` files where they are needed;
  - verify LNC and logical cores per device, re-derive TP for its HBM size, and test MXFP8;
  - compile caches are not portable between trn2 and trn3.
- **P5:**
  - already in the `cudaefa` pool, which supports capacity reservations;
  - compare `qwen3-32B-vllm/rayservice.yaml` on P5 with `rayservice-trn2.yaml`, using the same model, lengths and
    client.

## 10. Open questions

1. Does the device plugin inject `NEURON_RT_VISIBLE_CORES`? (section 5)
2. Is there a Ray wheel for Python 3.14? (section 5)
3. Does the AL2023 Neuron AMI's driver support runtime 2.33?
4. Are concurrent warm starts from a shared cache safe? (section 6)
5. Should pods request whole devices (`aws.amazon.com/neuron`) or cores (`aws.amazon.com/neuroncore`)? Requesting
   cores would allow TP2 for 8B models.
