# Local AI Inference Recipes

Configuration recipes for running AI models on NVIDIA local hardware. Each recipe records the exact model checkpoint, the inference backend, and the settings that go with them, so you can copy a known-good setup instead of guessing at flags.

Note: this is a work in progress and is actively being developed. This repository is a fork, so treat the upstream project as the canonical source if you need to confirm anything.

## What a recipe is

A recipe is a plain YAML file you read and copy from. It is not a program, and there is nothing to install to browse the catalog.

Terms used throughout:

- **Checkpoint**: the specific published model weights a recipe was tested against.
- **Backend**: the runtime that serves the model, such as llama.cpp or vLLM.
- **Precision**: the number format used for weights and activations, for example NVFP4, FP4/FP8 mixed, W4A16, or Q4_K_M.
- **Endpoint**: the address the backend serves the model on once it is running.

## Repository layout

- `models/` - one directory per model, then hardware, then operating system, then backend, then precision. The leaf holds `recipe.yaml` and, where measurements exist, `performance.yaml`.
- `catalog/` - definitions the recipes refer to: `catalog/hardware/` (one YAML per machine, such as DGX Spark, DGX Station, RTX PRO, GeForce RTX, RTX Spark), `catalog/backends/` (llama-cpp, vllm), and `catalog/precisions.yaml`.
- `catalog.json` - index of the recipes in this repository.
- `recommended_catalog.json` - a curated subset, grouped by backend and operating system.
- `docs/` - static HTML pages, starting at [docs/index.html](docs/index.html), with per-hardware pages.

## Coverage

Hardware families present under `models/` and `catalog/hardware/`: DGX Spark, DGX Station, RTX PRO, RTX Spark, and GeForce RTX. Operating systems covered are Linux and Windows. Not every model has a recipe for every combination.

## Run a recipe

The exact commands, environment variables, and client examples are listed inside each `recipe.yaml`, not in this README. The general order:

1. Pick a model and your exact hardware configuration.
2. Open the matching `recipe.yaml` under `models/` and read the prerequisites, limitations, and safety guidance.
3. Set whatever environment variables that recipe names, such as a Hugging Face token limited to the models you need.
4. Run the setup command from the recipe, if it has one.
5. Run the launch command.
6. Use the client example in the recipe to test the endpoint.

## Recommended configurations

[recommended_catalog.json](recommended_catalog.json) lists a curated set of standout recipes, grouped by backend and operating system. The full index is [catalog.json](catalog.json).

## Other files

- [AGENTS.md](AGENTS.md), `skills/`, `templates/` - guidance and scaffolding for working in this repository.
- [SECURITY.md](SECURITY.md) - how to report security issues.
- [ADVERSARIAL_REVIEW.md](ADVERSARIAL_REVIEW.md) and [UPSTREAM_FINDINGS.md](UPSTREAM_FINDINGS.md) - review notes on the content.

## License

Files are Apache-2.0 licensed (see [LICENSE](LICENSE)) unless the file says otherwise. For example, the `.yaml` and `.html` files are NVIDIA Proprietary. Third-party notices are in [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES).

## Feedback

This repository does not accept external contributions (no pull requests).

If a recipe appears incorrect or outdated, or you would like to request support for another model or hardware configuration, please open an issue.
