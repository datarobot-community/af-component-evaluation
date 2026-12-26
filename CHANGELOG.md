# Changelog

What changed in each release, so anyone pinned to a tag can tell whether a bump is safe.

This project is in beta. The version lives in `[project].version` in the root `pyproject.toml`, and
that is what gets tagged: merging to `main` tags exactly the number the file declares and cuts a
GitHub release for it. A merge that did not bump the version publishes nothing, so the bump is the
release decision and it belongs in the pull request that earns it.

To ship a change: bump `[project].version`, run `uv lock` so the lockfile records the same number,
and add a heading here for it with your bullets underneath. CI fails a pull request whose changelog
has no heading for the version being released. For a change with no user-visible effect, apply the
`skip-changelog` label instead of inventing a version for it.

The format is deliberately plain: one flat list of bullets per release, no Added / Changed / Fixed
subsections. Say what changed and why someone consuming this component would care.

Releases before this file was added are described in the
[GitHub releases](https://github.com/datarobot-community/af-component-evaluation/releases).

## 11.13.1 - 2026-12-26
- Raise the minimum `filelock` version from `>=4.2.1` to `>=4.3.0`.
- Add a minimum version for `httpcore2`: `>=2.10.0`.
- Add a minimum version for `httpx2`: `>=2.12.0`.
- Raise the minimum `litellm` version from `>=1.100.4` to `>=1.101.0`.

## 11.13.0 - 2026-11-03
- Fix go-task flakes

## 11.10.65 - 2026-10-28
- Raise the minimum `hydra-core` version from `>=1.3.7` to `>=1.3.8`.
- Raise the minimum `litellm` version from `>=1.96.2` to `>=1.100.4`.

## 11.10.64 - 2026-10-27
- Add a minimum version for `filelock`: `>=4.2.1`.
- Raise the minimum `setuptools` version from `>=83.0.0` to `>=84.1.0`.
- Raise the minimum `virtualenv` version from `>=21.14.9` to `>=21.14.13`.

## 11.10.63 - 2026-10-25
- Add a minimum version for `pillow`: `>=13.0.0`.

## 11.10.62 - 2026-10-22
- Raise the minimum `virtualenv` version from `>=21.7.13` to `>=21.14.9`.

## 11.10.61 - 2026-10-21
- Add a minimum version for `certifi`: `>=2026.10.19`.

## 11.10.60 - 2026-10-21
- Add a minimum version for `pillow`: `>=12.3.0`.

## 11.10.59 - 2026-10-20
- Raise the minimum `aiohttp` version from `>=3.14.3` to `>=3.14.4`.

## 11.10.58 - 2026-10-20
- Add the `response_similarity.yaml` (judge-free) and `response_acceptability.yaml` (judge) pipelines, each with its own sample dataset. Each case lists `acceptable_responses`; similarity reports a 0-1 range and the judge rates 1-5. Raises the `datarobot-genai[eval]` pin from `>=0.27.6,<0.28.0` to `>=0.30.3,<0.31.0`, the first release with these benchmarks.
- Document `benchmark.params` (pick the similarity metric) and `run.pass_threshold` (where `passed` flips), and add a "Choosing how to score a response" guide to the benchmarks docs and the agent skill.

## 11.10.57 - 2026-10-19
- No minimum version changed; the generated dependency block was rewritten.

## 11.10.56 - 2026-10-15
- Raise the minimum `gitpython` version from `>=3.1.60` to `>=3.1.62`.
- Raise the minimum `mako` version from `>=1.3.12` to `>=1.4.2`.

## 11.10.55 - 2026-10-14
- Add a minimum version for `hpack`: `>=4.2.0`.
- Add a minimum version for `oauthlib`: `>=4.0.0`.
- Add a minimum version for `sentence-transformers`: `>=5.6.0`.
- Add a minimum version for `uv`: `>=0.12.18`.

## 11.10.54 - 2026-10-09
- Raise the minimum `banks` version from `>=2.4.5` to `>=2.5.1`.
- Raise the minimum `hydra-core` version from `>=1.3.4` to `>=1.3.7`.

## 11.10.53 - 2026-10-07
- Replace the legacy team with `agent-lifecycle` in CODEOWNERS (ALIFE-14).
- Add a minimum version for `fsspec`: `>=2026.6.0`.
- Add a minimum version for `langgraph-sdk`: `>=0.4.4`.
- Add a minimum version for `multidict`: `>=6.9.1`.
- Add a minimum version for `pymongo`: `>=4.18.2`.
- Add a minimum version for `virtualenv`: `>=21.7.13`.
- Add a minimum version for `werkzeug`: `>=3.1.9`.

## 11.10.52 - 2026-10-07
- Local overrides config

## 11.10.51 - 2026-10-05
- Add a minimum version for `anyio`: `>=4.14.2`.
- Raise the minimum `jupyterlab` version from `>=4.5.10` to `>=4.6.4`.
- Add a minimum version for `langchain-nvidia-ai-endpoints`: `>=1.4.2`.
- Raise the minimum `litellm` version from `>=1.84.0` to `>=1.96.2`.
- Raise the minimum `notebook` version from `>=7.5.6` to `>=7.6.3`.
- Raise the minimum `pyjwt` version from `>=2.13.0` to `>=2.15.0`.
- Raise the minimum `pypdf` version from `>=6.16.1` to `>=6.19.0`.
- Raise the minimum `tornado` version from `>=6.5.8` to `>=6.5.9`.
- Raise the minimum `urllib3` version from `>=2.7.0` to `>=2.8.0`.

## 11.10.50 - 2026-09-21
- Add a minimum version for `mkdocs-material`: `>=9.7.7`.

## 11.10.49 - 2026-09-18
- Raise the minimum `gitpython` version from `>=3.1.59` to `>=3.1.60`.
- Raise the minimum `jupyter-server` version from `>=2.20.0` to `>=2.21.0`.
- Add a minimum version for `pydantic-settings`: `>=2.14.2`.
- Raise the minimum `soupsieve` version from `>=2.8.4` to `>=2.9.0`.

## 11.10.48 - 2026-09-14
- Enable dr-auto-merge for cve-sync PRs

## 11.10.47 - 2026-09-14
- Add docs as co-codeowner for documentation

## 11.10.46 - 2026-09-11
- Enable auto-merge in af-component-evaluation. `dr-auto-merge` now approves and merges
  Dependabot's grouped github-actions bump without a human, once every check named in
  `.github/automerge.yaml` has reported green. The approval and the merge happen on separate
  polls, so there is always a window to intervene, and the `main` ruleset still requires every
  status check with no bypass, so a failing PR cannot be merged by this or any other route.

## 11.10.45 - 2026-09-11
- Hand a failing automerge PR to a human instead of letting it stall. When a check has actually
  failed, or the PR falls outside the policy's file limits, `dr-auto-merge` now removes the
  `automerge` label, applies `00 - Ready for Review`, and comments explaining what went wrong.
  Transient states (checks still running, a settle window, a branch behind base) still just wait
  for the next poll. Requires `0.0.28` of the shared workflow.

## 11.10.44 - 2026-09-11
- Replace the Dependabot self-merge workflow with the shared `automerge` workflow, driven by
  the `dr-auto-merge` GitHub App. Dependabot's grouped github-actions bump is now approved and
  merged unattended once every check named in `.github/automerge.yaml` has reported green.
  Starts in `report` mode, which merges nothing.
- Bump the `ensure-labels` caller to `0.0.27` so the `automerge` and Dependabot ecosystem
  labels are created. Dependabot silently ignores a label that does not exist in the repo, so
  this has to land before the label is useful.

## 11.10.43 - 2026-09-11
- Add a minimum version for `crewai-tools`: `>=1.15.21`.

## 11.10.42
- Enable Github Application for opening PRs

## 11.10.41 - 2026-09-03
- Raise the minimum `banks` version from `>=2.4.2` to `>=2.4.5`.
- Add a minimum version for `datasets`: `>=5.0.1`.
- Add a minimum version for `gitpython`: `>=3.1.59`.
- Add a minimum version for `langchain-core`: `>=1.3.3`.
- Add a minimum version for `litellm`: `>=1.84.0`.
- Add a minimum version for `mako`: `>=1.3.12`.
- Raise the minimum `mistune` version from `>=3.3.0` to `>=3.3.3`.
- Add a minimum version for `ujson`: `>=5.13.0`.

## 11.10.40 - 2026-09-02
- Raise the minimum `pypdf` version from `>=6.15.0` to `>=6.16.1`.
- Raise the minimum `tornado` version from `>=6.5.7` to `>=6.5.8`.
- Raise the minimum `transformers` version from `>=5.5.0` to `>=5.10.0`.

## 11.10.39 - 2026-09-02
- Add a minimum version for `hydra-core`: `>=1.3.4`.

## 11.10.38 - 2026-09-01
- Raise the minimum `nltk` version from `>=3.10.2` to `>=3.10.3`.

## 11.10.37 - 2026-09-01
- Move the cve-sync workflow onto the shared reusable workflows in
  `datarobot-oss/cve-sync`, so a fix to the automation reaches this repo on its next
  scheduled run instead of needing a pull request here.
- `.taskfiles/cve-sync.yml` is now generated from upstream and refreshed automatically,
  so it can no longer drift. Do not edit it by hand.

## 11.10.36 - 2026-08-31
- Raise the `nltk` floor from `>=3.10.0` to `>=3.10.2`.
- Regenerate `template/*/uv.lock` from the updated template so a rendered component picks the new
  minimums up.

## 11.10.35 - 2026-08-28
- Re-sync cve-sync and remove dependencies that aren't used.

## 11.10.34 - 2026-08-24
- Raise the `pip` floor from `>=26.1.2` to `>=26.2`.
- Regenerate `template/*/uv.lock` from the updated template so a rendered component picks the new
  minimums up.

## 11.10.33 - 2026-08-20
- Upgrade automation policies

## 11.10.32 - 2026-08-20
- Add automated cve-sync monitoring policies

## 11.10.31 - 2026-08-19
- Upgraded the shared `datarobot-oss/github-actions` workflows from `0.0.18` to `0.0.24`. The backport
  workflow now refuses a pull request whose head branch lives in a fork and stops inheriting the
  repository's default token permissions, which matters because it runs on `pull_request_target` with
  write access and secrets. The Slack team mention and the digest's status icons moved out of the
  shared workflows and into this repo's own caller, where they are visible and editable.
- Releases are now cut from `[project].version` in `pyproject.toml` rather than by incrementing the
  latest tag. The tag, the declared version, and the lockfile now agree by construction. Previously
  the declared version sat at `0.1.0` from the initial commit while releases ran to `11.10.30`,
  because nothing read the file and nothing checked it.
- Added this changelog and a pull-request check requiring every change to file an entry under the
  version it releases. Waivable with a `skip-changelog` label, and skipped for bot-authored pull
  requests, since Dependabot can neither edit a changelog nor bump the version.
