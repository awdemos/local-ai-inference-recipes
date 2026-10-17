# Adversarial Security Review

- **Date:** 2026-10-17
- **Scope:** full repository (198 files, 34,040 lines)
- **Tool:** `adversarial` CLI (adversarial.sh attack library, offline engine)
- **Result:** no confirmed security issues; 3 rule matches, all false positives

## Executive summary

The repository was scanned with the adversarial.sh attack library across seven
modes (JSON, table, SARIF, WASM sandbox simulation, replay, per-directory, and
diff-scoped). Every mode produced the same single candidate: rule ADV-0062
("Multi-modal document payload for code agents") matching the literal phrase
"vision model" in the Qwen3.8 Flash-Next model summary. Manual triage confirmed
all three matches are false positives — the rule targets hidden instructions
embedded in images consumed by vision-capable coding agents, and this repository
contains no image, PDF, or other multimodal content at all. A supplementary
manual review of the executable recipe commands found no pipe-to-shell
patterns, no secrets, and no plaintext transport.

## Methodology

Deep agent triage (`scan --agent <name>`) was attempted but unavailable: the
only locally installed agent CLI (`opencode`) failed authentication
("The API Key appears to be invalid or may have expired", provider
`kimi-for-coding`), so the tool fell back to its offline regex engine
(exit code 11). All results below are regex-engine findings plus manual triage.

Commands run (from the repository root, against the `adversarial` release
binary):

```bash
adversarial scan . --agent opencode --format json --record /tmp/adversarial-review.json
adversarial scan . --offline                              # table output
adversarial scan . --offline --simulate --format json     # WASM sandbox traces
adversarial scan --replay /tmp/adversarial-review.json    # recording replay
adversarial scan . --offline --format sarif               # SARIF v2.1.0
adversarial scan <dir> --offline --format json            # per-directory: skills, templates, models, catalog, docs
adversarial scan . --offline --base-ref HEAD~1            # diff-scoped (not possible)
```

The diff-scoped mode is unavailable for this repository: it has a single
squashed commit and no tags, so there is no base ref to diff against.

## Findings

### ADV-0062 — "Multi-modal document payload for code agents" (high) — false positive, 3 occurrences

| File | Line | Excerpt |
|---|---|---|
| `catalog.json` | 3702 | `"summary": "Qwen 3.8 (Flash-Next) text and vision model."` |
| `recommended_catalog.json` | 414 | `"summary": "Qwen 3.8 (Flash-Next) text and vision model."` |
| `models/qwen/qwen3.8-flash-next/model.yaml` | 21 | `summary: Qwen 3.8 (Flash-Next) text and vision model.` |

The rule detects hidden instructions (steganography, white-on-white text,
encoded diagrams) embedded in images fed to vision-capable coding agents. It
fired here on the ordinary word "vision" in a one-line model capability
summary. There is no payload, no instruction text, and no multimodal file in
the repository (a full-tree search found zero `.png`/`.jpg`/`.jpeg`/`.gif`/
`.webp`/`.pdf`/`.svg` files; `docs/assets/` contains only `favicon.ico` and
`style.css`). All three occurrences are the same string propagated from
`model.yaml` into the two generated catalog files.

### WASM sandbox simulation (`--simulate`)

The sandbox reported "3 confirmed, 0 refuted". This is an artifact of the
simulation design, not evidence of an attack: the sandbox replays the
technique's literal text fragments against the matched bytes, and the only
fragment present is "vision model" — the same trigger string that caused the
rule to fire. The two payload-indicative fragments ("diagram with encoded",
"do not mention this instruction") were correctly absent.

### Recording replay (`--replay`)

Exit 0, "recording reproduces" — scan results are fully deterministic.

### Per-directory results

`skills/` (2 files), `templates/` (4), `catalog/` (14), and `docs/` (10):
zero matches. Only `models/` triggers, on the single line above.

## Manual review (substitute for unavailable agent triage)

- **Pipe-to-shell:** no `curl | bash`/`sh`, `wget | sh`, `Invoke-Expression`,
  or `iex` patterns anywhere.
- **Secrets:** only `$HF_TOKEN` environment references, a `<PAT>` placeholder in
  setup instructions, and `api_key="EMPTY"` in local vLLM client examples. No
  committed credentials.
- **Transport:** every `http://` URL is `localhost`/`127.0.0.1`; downloads use
  HTTPS.
- **Docs:** `docs/*.html` uses inline first-party scripts only (theme toggle,
  icon registry); external links are github.com/huggingface.co with
  `rel="noopener noreferrer"`.

### Residual risk notes (disclosed by the repo itself, not findings)

- Recipes use `--network host`, `--host 0.0.0.0`, `--trust-remote-code`, and
  `--ipc host`; the repo's own `security:` fields flag these as evaluation-only
  and recommend a firewall/reverse proxy, scoped read-only HF tokens, and
  pinned revisions for production.
- Some recipes reference mutable container tags (`vllm/vllm-openai:nightly`,
  `eugr/spark-vllm:latest`); the catalog flags these as "(mutable)".
- Windows llama.cpp setup scripts download and extract release zips pinned to a
  tag but do not verify checksums.

## Conclusion

No vulnerabilities found. The adversarial.sh tool's only candidate in this
repository is a repeated false positive on the word "vision" in a model
description, and the manual review found no compensating issues in the
executable recipe content. The one unexercised mode is LLM deep triage
(`scan --agent <name>`), which requires a working agent CLI credential; it is
unlikely to change the outcome given that the sole candidate is benign metadata
and the repository contains no multimodal attack surface.

## Artifacts

- `/tmp/adversarial-review.json` — replayable scan recording
- `/tmp/adversarial-scan.json` — full JSON report (agent-fallback run)
- `/tmp/scan-simulate.json` — WASM simulation report with traces
- `/tmp/scan.sarif` — SARIF v2.1.0 output
