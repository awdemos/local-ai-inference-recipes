# AGENTS.md — agent notes for local-ai-inference-recipes

## What this is

NVIDIA's catalog of recommended recipes for running AI models on local
NVIDIA hardware. Each recipe pins an exact model checkpoint, inference
backend version, and launch configuration. The repo is data, not code: there
is no build system, no test suite, and no generator scripts in-repo.

## Layout

- `models/<builder>/<model>/model.yaml` — model metadata (builder, family,
  modalities, availability).
- `models/<builder>/<model>/<hardware>/<os>/<backend>[/<precision>[/<variant>][/<N>gb]]/`
  — one `recipe.yaml` per recipe, optional `performance.yaml`. Path segments
  MUST match the corresponding fields inside the file (`hardware`, `os`,
  `backend`, precision slug, and `min_vidmem_gb` ↔ the `<N>gb/` folder).
- `catalog/` — source data: `hardware/*.yaml` (SKUs and multi-GPU
  configurations), `backends/*.yaml`, `precisions.yaml`.
- `templates/` — starting points for new files. `recipe.yaml` (vLLM
  container), `recipe-noncontainer.yaml` (llama.cpp native), `model.yaml`,
  `performance.yaml`. Match `schema_version` to the template.
- `catalog.json`, `recommended_catalog.json` — GENERATED, fully-resolved
  output derived from the YAML sources (deprecated/withheld recipes already
  filtered out, ambiguous defaults pre-resolved). Do not hand-edit; change
  source YAML instead. When looking up what to run, read these JSON files,
  not the raw `models/**` or `catalog/**` YAML — see
  `skills/find-recipe/SKILL.md` for the matching procedure.
- `docs/` — GENERATED static site, checked in. Fix content at the source
  (recipe YAML / catalogs), not in the HTML.
- `skills/find-recipe/` — agent-facing skill for matching hardware + OS +
  backend to a runnable recipe.

## Recipe conventions

- Every `recipe.yaml` and `model.yaml` carries the NVIDIA SPDX header
  (`LicenseRef-NvidiaProprietary`). Repo license is Apache-2.0 (`LICENSE`)
  unless a file says otherwise. Keep the header on new files.
- Launch/setup commands are the product: preserve every flag, quote, and
  line continuation exactly as shipped. Never edit, reorder, or "clean up"
  a command, and never combine commands or flags across a primary launch
  and its `alternatives[]`.
- `status: optimized` requires a `validation:` block (driver, CUDA, OS,
  Python versions) AND a sibling `performance.yaml` with measured results.
  Use `experimental` until then, and call out experimental status to users.
- `security:` is a real operational constraint, not boilerplate — surface
  it before any setup/launch command (recipes commonly use
  `--network host` + `--host 0.0.0.0`, i.e. exposed on host interfaces).
- Never fabricate a field that is `null` or missing; say it's unspecified.
- Recipes were AI-assisted and carry an explicit "independently review and
  validate" disclaimer — treat values as claims to verify, not ground truth.

## Working in this repo

- No tests or CI to run; the checks that exist are: YAML parses, path
  segments match file fields, and new files follow a template's schema.
- Git history is a single squashed commit per release, no tags — there is
  no base ref for diff-scoped tooling.
- External contributions are not accepted (no pull requests, per README) —
  issues only.
- `ADVERSARIAL_REVIEW.md` at the root records a 2026-10-17 adversarial
  security review (no findings; only false-positive rule matches).

## CI policy

Never use GitHub Actions in this project. Do not create or commit `.github/workflows/` files, ever. If automation is needed, run it locally.
