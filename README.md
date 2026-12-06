# HRX Loom Library — gfx1152 community fork

This is a downstream fork of the [official HRX Loom library](https://github.com/ROCm/hrx-loom-library), focused on serving additional model packages on AMD `gfx1152` hardware. It retains the upstream catalog and adds tested Qwen4 and Inkling deployments.

Each model includes its Loom programs, a machine-readable model card, supported
checkpoint variants, serving presets, and correctness checks. Shared programs,
kernels, and motifs provide building blocks for other models and applications.
The [HRX System SDK](https://github.com/ROCm/hrx-system/tree/main/loom) supplies
the compiler, runtime, and tools; this repository supplies the implementations.
This is an inference library, not a training framework or checkpoint mirror.
Weights are fetched from their publishers under their respective licenses.
A checkpoint alone is not a Loom implementation: the model's programs must
support its architecture, format, and execution target.

## gfx1152 support

The following packages have been built from this fork and smoke-tested with the
HRX source checkout on an AMD Radeon 860M Graphics device (`gfx1152`):

| Model | Checkpoint variant | Inputs | Context | Default output |
| --- | --- | --- | ---: | ---: |
| [Qwen4-35B-A3B](model/Qwen/Qwen4-35B-A3B/) | Q4_K_M + MTP + BF16 vision | Text, image | 1,048,576 | 4,096 |
| [Inkling-2-Mini](model/thinkingmachines/Inkling-2-Mini/) | UD-Q4_K_XL + draft | Text | 131,072 | 8,192 |

Preparation and minimal chat requests succeeded for both packages. Preparation
took approximately 81 seconds for Qwen4 and 76 seconds for Inkling in the
smoke-test environment; these are startup observations, not performance
benchmarks.

### Run Qwen4

```sh
loom-fetch https://raw.githubusercontent.com/MichaelTheBrute/hrx-loom-library-gfx1152/main/model/Qwen/Qwen4-35B-A3B/model.json \
  --preset=chat --output=./qwen4-35b-a3b
loom-serve --model=./qwen4-35b-a3b/model.json \
  --device=amdgpu:// --listen=127.0.0.1:8082
```

The loaded API model name is `qwen4-35b-a3b`.

### Run Inkling

```sh
loom-fetch https://raw.githubusercontent.com/MichaelTheBrute/hrx-loom-library-gfx1152/main/model/thinkingmachines/Inkling-2-Mini/model.json \
  --preset=chat --output=./inkling-2-mini
loom-serve --model=./inkling-2-mini/model.json \
  --device=amdgpu:// --listen=127.0.0.1:8083
```

The loaded API model name is `inkling-2-mini`.

See each model's [Qwen4 overview](model/Qwen/Qwen4-35B-A3B/OVERVIEW.md) or
[Inkling overview](model/thinkingmachines/Inkling-2-Mini/OVERVIEW.md) for
model-specific details, licensing, and request examples.

## Run a model

Install the **`hrx-loom` SDK with its optional `[hf]` extra** using the
[installation guide](https://rocm.github.io/hrx-system/loom/getting-started/acquiring-loom/),
which covers Linux and Windows prerequisites. With a supported AMD GPU,
fetch Moonshine Streaming Tiny and start its speech-recognition service:

```sh
loom-fetch https://raw.githubusercontent.com/ROCm/hrx-loom-library/main/model/moonshine-ai/moonshine-streaming-tiny/model.json --preset=streaming --output=./moonshine
loom-serve --model=./moonshine/model.json --device=amdgpu --listen=127.0.0.1:8080
```

No repository clone or Bazel build is needed. Fetch copies the selected
programs, verifies locked assets, and reuses cached weights. The SDK
compiles the programs when serving. AMD device access uses libamdf and the
operating-system driver; it does not require a ROCm SDK installation.

Continue with the [Moonshine request example](model/moonshine-ai/moonshine-streaming-tiny/OVERVIEW.md#acquire-and-serve)
to transcribe a recording, or [choose another model](model/README.md).
The [fetch-to-serve guide](https://rocm.github.io/hrx-system/loom/serving/workflows/fetch-and-serve/)
covers discovery, gated downloads, offline use, and custom serving settings.
Each model's overview owns its hardware requirements, supported inputs, and
complete request examples.

## Relationship to upstream

This fork is maintained independently for gfx1152 users. The model additions do
not modify Loom's compiler or runtime; they are model-specific programs, cards,
provider declarations, and asset metadata. The `upstream` Git remote remains
the official library so this fork can receive future upstream updates.

Model cards and programs can live in any GitHub, Hugging Face, or HTTPS-hosted
repository and can be used directly with `loom-fetch`. If you are interested
in broader gfx1152 support, please share results or open a discussion with the
upstream maintainers at [ROCm/hrx-loom-library](https://github.com/ROCm/hrx-loom-library).

## Make it yours

Use this fork as a starting point for your own hardware-specific model
packages, or publish an independent repository using the same model-card format
and public Loom build rules. We do not redistribute model weights.

- [Author or adapt a model](docs/model-authoring.md): start from a fork, build
  and test a package, iterate with a local compiler, and publish your own card.
- [Develop reusable components](docs/component-authoring.md): placement,
  production/test declarations, dependencies, and local checks.
- [Contribute to the official library](CONTRIBUTING.md): scope and review
  expectations. Model additions are coordinated with maintainers while the
  library's organization and contribution workflow are being established.

## Development

For local changes, use the public Loom build rules and a clean HRX source
checkout:

```sh
python dev.py setup --hrx-source=/path/to/hrx-system
python dev.py format --check
python dev.py lint
python dev.py test
python dev.py build
```

The model packages include their Loom programs, machine-readable cards, serving
presets, asset locks, and package-level format/source-policy tests. Weights
remain outside the Git repository.
