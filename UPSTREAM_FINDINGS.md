# Upstream Findings — filed as issues on NVIDIA/local-ai-inference-recipes

- **Date:** 2026-10-17
- **Origin:** adversarial security review of this repo (see `ADVERSARIAL_REVIEW.md`)
- **Channel:** issues only (the repo does not accept pull requests)

Four issues were filed upstream. Each entry below records the issue URL and
the full body as submitted.

## #2 — Suggestion: add AGENTS.md to guide AI coding agents working in this repo

https://github.com/NVIDIA/local-ai-inference-recipes/issues/2

Proposes adding an `AGENTS.md` at the root. The full proposed file content is
embedded in the issue; the committed copy in this branch is the reference
(`AGENTS.md`).

## #3 — Windows llama.cpp setup downloads release ZIPs without checksum verification

https://github.com/NVIDIA/local-ai-inference-recipes/issues/3

The Windows llama.cpp setup commands (e.g. in `recommended_catalog.json` and
the corresponding `models/**/recipe.yaml` files) download release ZIPs from
the GitHub Releases API and extract them without verifying any checksum or
signature. If a release asset is compromised in transit (or a tag is
re-pointed), the user executes attacker-controlled binaries with a recipe
they trust.

Details:

- The setup flow is: query
  `https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/<tag>` →
  take the first asset matching `cudart-llama-bin-win-cuda-*-x64.zip` /
  `llama-*-bin-win-cuda-*-x64.zip` → `Invoke-WebRequest` download →
  `Expand-Archive` → add to `PATH`.
- The tag is pinned (e.g. `b11574`), which is good, but GitHub release assets
  are mutable and there is no digest check after download.
- The match uses `-like "*-x64.zip"` with `Select-Object -First 1`, so an
  attacker who adds a malicious asset to a release could influence which file
  is picked.

Suggestion: verify a SHA-256 (or the GitHub artifact digest) of each
downloaded ZIP against a value pinned in the recipe before `Expand-Archive`,
or pin the asset by exact name + digest.

## #4 — Recipes reference mutable container tags (nightly/latest), weakening reproducibility

https://github.com/NVIDIA/local-ai-inference-recipes/issues/4

Several recipes reference mutable container tags, which means the same recipe
can pull different image contents over time and silently change what users
run:

- `vllm/vllm-openai:nightly` (noted as "(mutable)" in `recommended_catalog.json`)
- `eugr/spark-vllm:latest` (community image, noted "(mutable)")
- `eugr/spark-vllm-b12x:latest`

The catalog already flags these as mutable, which is appreciated — but a
recipe's value is reproducibility, and a moving tag undermines it as well as
auditability (a digest-pin is the stronger guarantee).

Suggestion: where a recipe needs a mutable tag (e.g. nightly tracking),
consider also pinning the tested image by digest (`image@sha256:...`) in
addition to the tag, or preferring the immutable nightly build tags that
already exist (e.g. `nightly-<sha>`, which some recipes use).

## #5 — vLLM recipes default to --network host + 0.0.0.0 with unauthenticated API; consider safer example defaults

https://github.com/NVIDIA/local-ai-inference-recipes/issues/5

Most vLLM recipes combine `--network host` with `--host 0.0.0.0`, exposing
the OpenAI-compatible server unauthenticated on all host interfaces, and the
client examples use `api_key="EMPTY"`. The recipes' own `security:` fields
disclose this ("Evaluation configuration only... use a firewall or reverse
proxy"), which is good practice — but a user who copies the launch command
and skips the note ends up with an unauthenticated LLM endpoint reachable
from their LAN.

Suggestion, one of:

- Default examples to `--host 127.0.0.1` and note that `--host 0.0.0.0`
  requires auth/a firewall.
- Add an explicit `--api-key`-style flag to the launch examples so exposure
  requires a deliberate choice.
- Keep the commands as-is but surface the exposure warning more prominently
  (e.g. in `prerequisites` rather than only in `security`).

Not a vulnerability in the strict sense — the risk is the gap between the
recipe's defaults and what a copy-paste user will actually run.

---

### Not filed

The three ADV-0062 "vision model" rule matches from the adversarial scan are
false positives in the scanning tool, not defects in the repo, and were not
filed as issues.
