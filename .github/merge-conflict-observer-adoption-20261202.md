# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/hermes-ollama-pack` on `main`, starting from commit
`7471597e0b67be0271794edb56637f84c230ac59` (tree `6736233804a9e2719e694e9cd5d7693d98a759d9`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This is a scoped repository-infrastructure adoption plan, not a model-training, runtime-promotion or track-completion claim. The health target remains at least 9.5/10; current model/project health is not assessed here. Existing plans, registry status and source/data/adapter ownership remain authoritative. This addition leaves runtime packaging, model files, normalization behavior and the existing offline-AI/privacy work in PRs #6/#10 unchanged. No runtime endpoint is contacted and no adapter or export is acquired, packaged or promoted.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #10 (`287257aa39f5`), #6 (`166dacb95da5`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The documented scripts/normalize_runtime_json.py --self-test passes all seven existing positive/negative cases without a live runtime. Separately, the existing hub track-consistency checker fails because the registered model-runtime-qualification_20261108 directory lacks metadata.json. That baseline owner-lane gap is retained. Live Ollama/MLX/LM Studio smoke, full hub readiness and measured health are unqualified. Current required checks and owner reconciliation remain before integration; no receiving-main operation is claimed.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[README.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/CONTRIBUTING.md)

[CONDUCTOR.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/CONDUCTOR.md)

[conductor/workflow.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/conductor/workflow.md)

[conductor/tracks.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/conductor/tracks.md)

[conductor/contracts.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/conductor/contracts.md)

[.github/pull_request_template.md](https://github.com/edithatogo/hermes-ollama-pack/blob/7471597e0b67be0271794edb56637f84c230ac59/.github/pull_request_template.md)
