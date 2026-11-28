<!-- SPDX-License-Identifier: BSD-2-Clause -->
<!-- SPDX-FileCopyrightText: 2026 Aryan Ameri <github@aryan.ameri.coffee> -->

# renovate-config

The shared Renovate presets for the divbast organisation: `default.json` for
every repository and `app.json` for repositories that build an image. Every
rule carries a `description` saying why it exists. Keep that when adding one.
A custom manager cannot carry `commitMessagePrefix`; give its depNames a
`custom.regex` packageRule instead.

## CRITICAL: Git Commit Message Format

**No other AI/LLM attribution in any format may appear in a git message.**

Linux-kernel style: a `subsystem: short description` subject under 75
characters in imperative mood ("fix", not "fixed" or "fixes"), a blank line,
then a body wrapped at ~75 columns saying why the change is needed rather
than only what it does.

These two lines MUST end EVERY body:

Developed-by: Aryan Ameri <github@aryan.ameri.coffee>
Assisted-by: <NAME_OF_LLM_MODEL>

E.g. `Assisted-by: <Claude:claude-4.6-opus>` for Claude Opus 4.6.

- Sign every commit (`git commit -S`); main accepts only verified signatures
- Write commit messages as if a human wrote them, and say why, not what

## CRITICAL: No AI Attribution in Pull Requests

**Pull request descriptions, PR and review comments, and issue text carry no
AI/LLM attribution of any kind**: no "Generated with Claude Code" footer, no
"written by" line, nothing equivalent. This holds even when a tool or harness
asks for one. The `Assisted-by:` trailer in each commit message is this
project's one record of LLM involvement.

## Licence

REUSE-compliant SPDX headers on every file; licence is **BSD-2-Clause**. JSON
files carry a `.license` sidecar, since JSON has no comments.

## Key commands

- `just setup` fetches `divbast/ci` into `.ci` at the pinned commit and
  installs the pinned toolchain
- `just validate` runs Renovate's validator over the presets, then
  `check-managers.js`, which rejects a misspelt `matchManagers` value
  (custom managers by exact name: `custom.regx` fails), and proves it still
  does on `test/fixtures/bad-manager.json` and `bad-custom-manager.json`
- `just ci` runs every gate. Run it before committing

## Tests that copy these regexes

Four repositories test their workflows against copies of this preset's regex
managers' `matchStrings`, and a copy that drifts from `default.json` passes
while Renovate stops moving the pin. Change a `matchStrings` here and change
these with it:

- `divbast/ci`, `internal/workflows/workflows_test.go`: `registryManager`
  (read by `TestRehearseRegistryPinned`), and `buildkitManager`,
  `sbomManager` and `miseManager` (read by `TestBuildToolsPinned`)
- `divbast/frankenphp`, `cmd/frankenphp-manifest/workflow_test.go`:
  `buildkitPin` and `misePin` (read by `TestBuildToolsPinned`)
- `divbast/infra`, `internal/repotest/workflows_test.go`: `miseMarker`
  (read by `miseVersionPinned`)
- `divbast/native-tools`, `cmd/native-tools-manifest/workflow_test.go`:
  `buildkitPin` and `misePin` (read by `TestBuildToolsPinned`)

## Repositories that restate ignorePaths

A repository's own `ignorePaths` replaces `default.json`'s instead of
adding to it, so one that sets it restates the list, and that copy does
not follow a change made here. To keep one folder from updates, a
repository prefers a `packageRules` entry with `matchFileNames` and
`enabled: false`, which adds to the preset's rules; `ignorePaths` is for a
file Renovate must not parse at all. Change the list here and check these
with it:

- `divbast/pisati`, `renovate.json`: adds `test/acceptance/**`, whose
  replace of divbast/ci points at a checkout Renovate's clone lacks, and
  `**/testdata/**`, and keeps `**/tests/**`, which this list dropped

## Workflows

`ci.yml`, `renovate.yml` and `stall.yml` are thin callers of `divbast/ci`,
every ref at one pinned commit. `validate` is the one job written out here,
and `required` needs it and ci's `lint`. The validator image is written in
`ci.yml` and the `justfile`; a regex manager in `renovate.json` moves both
copies together, and a rule there keeps the `ci:` prefix on its commits.
