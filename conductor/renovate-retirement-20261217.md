# Renovate replacement receipt — 17 December 2026

This configuration-only change retires the duplicate weekly Actions updater for
[repository-standards issue #2](https://github.com/edithatogo/repository-standards/issues/2).
The source inventory is bound to `4256da3c9b020b9371be3a449897c523109f2eef`
(42 complete recursive-tree entries, including 34 blobs; no truncation).

## Run before removal

[PR #12](https://github.com/edithatogo/hermes-ollama-pack/pull/12) received the reviewed
configuration at `2026-12-17T01:36:34Z`. Its exact-head native privacy and
configuration checks passed before receiving.
[Dependency Dashboard #13](https://github.com/edithatogo/hermes-ollama-pack/issues/13)
was updated at `2026-12-17T01:37:54Z`, after that merge, and contains the
complete appropriate extraction below with no warning/error sections. The
Ubuntu 26 proposal remains pending approval. This successful first hosted run
satisfies the applicable replacement prerequisite; onboarding alone was not
used as evidence.

The existing configuration extends `github>edithatogo/renovate-config`, enables
the pre-commit manager and requires manual review for named dependency updates.
Its immutable blob is `f0eb96d9b36b144ece97f24f06f7e16110643fe8`.
The removed six-line configuration, blob
`ca79ca5b4d5245d3dbcf49889b73d7fd0f076132`, scheduled only weekly GitHub Actions
updates. Removal follows the successful post-receiving run above.

## Coverage and qualification

| Source | Observed automated coverage |
| --- | --- |
| `.github/workflows/privacy-secrets.yml` | harden-runner, checkout and Ubuntu runner version |
| `.pre-commit-config.yaml` | Gitleaks v8.30.1, jumanjihouse hooks 3.0.0 and pre-commit hooks v6.0.0 |

The complete source tree has no Python/package environment manifest, lockfile,
Dockerfile or submodule manifest. Dataset/configuration JSON and model YAML are
not package declarations. The three Ollama Modelfiles are model packaging
inputs; they are not Docker image manifests. Renovate 45.36.0's
[manager registry](https://github.com/renovatebot/renovate/blob/45.36.0/lib/modules/manager/api.ts)
and [Dockerfile patterns](https://github.com/renovatebot/renovate/blob/45.36.0/lib/modules/manager/dockerfile/index.ts)
do not assign these model templates an automatic package manager.

The shared privacy action remains at the manually qualified immutable pin
`985503bc8eae58e7d6ef36a6e5427d0077e0193c`. The
[shared privacy standard](https://github.com/edithatogo/repository-standards/blob/f5ddb9438ee5fcd2583fb256549cc3a477a1d3af/docs/privacy-secrets-standard.md)
requires behavioral, hash-lock and canary qualification plus an explicit
consumer-pin update. Its absence from automatic dependency extraction is an
intentional ownership boundary.

Model identities, dataset provenance, hub-provided MLX/Hugging Face runtimes,
llama.cpp conversion tooling and local artifacts remain governed by
[Conductor](../CONDUCTOR.md) and [contracts](contracts.md). Their changes require
the existing model, provenance, benchmark or runtime evidence. This receipt
covers the version manifests above and the replaced Actions schedule; it makes
no model/runtime/benchmark readiness claim. No security setting, detector,
workflow, package version, model input or hub pointer is changed here.

The Gemma template names its model family; LFM and Qwen templates use the local
`__MODEL_DIR__` placeholder. These and the conversion scripts retain the
benchmark-promoted-adapter and runtime-smoke requirements in the existing
[workflow](workflow.md).

## Pull-request disposition and receiving gates

The complete open-PR endpoint read compiled at `2026-12-17T02:07:52Z` contains
2 owner-authored proposals: #6 and #11; none was authored by Dependabot.
There is no open Dependabot PR to merge, replace or close in this capture.
Those unrelated owner proposals retain their own histories and gates.

The candidate changes only `.github/dependabot.yml` and this dated receipt.
Local Python 3.12.16 validation on the candidate working tree:

- `python scripts/normalize_runtime_json.py --self-test`: passed.
- The conditional live-model smoke was not run: no configured model and
  corresponding runtime endpoint were available. No runtime-usability or
  benchmark-promotion claim is made.

Fresh exact-head native checks, independent source review and the latest main
and open-PR observations are required before this deletion receives. Training,
model downloads, live endpoint calls and benchmark promotion are outside this
configuration change. The broader estate issue remains open.
