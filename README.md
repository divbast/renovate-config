<!-- SPDX-License-Identifier: BSD-2-Clause -->
<!-- SPDX-FileCopyrightText: 2026 Aryan Ameri <github@aryan.ameri.coffee> -->

# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for the repositories
of the divbast organisation, so that each repository stops carrying its own
copy of the same settings.

## Presets

- `default.json` is for every divbast repository. It sets the commit style,
  the squash automerge, the subject prefix for tool and workflow updates, and
  the `build:` prefix for Dockerfile updates, the trivy lookup, and the Go and
  jq rules that apply wherever those tools appear. It extends Renovate's
  `config:best-practices`, which adds digest pins for Docker images and
  GitHub Actions, configuration migration PRs, pinned dev dependencies, the
  dashboard list of abandoned dependencies and a 3 day hold on npm packages.
  It lifts Renovate's hourly and concurrent PR limits, so a repository with
  many pending updates is not held back, refreshes lock files on Mondays
  and Tuesdays and merges those PRs by itself, and
  it carries four regex managers for build tools that no default manager
  reads in workflows: the BuildKit image (`image=moby/buildkit:v...@sha256:`),
  the SBOM scanner (`generator=docker/buildkit-syft-scanner:...@sha256:`),
  the rehearsal registry (a `docker run ... registry:...@sha256:` line under
  a `# renovate: registry` marker) and `MISE_VERSION` (under a
  `# renovate: datasource=github-releases depName=jdx/mise` marker). It
  holds every release of outside code for 3 days before proposing it, so a
  bad or pulled release has time to be found first. It never holds
  divbast's own (`divbast/**`, `github.com/divbast/**` and
  `ghcr.io/divbast/**`), which are built and tested in the divbast
  organisation. An update Renovate cannot date, such as a rebuilt digest
  on a registry that gives no timestamp, is not held, and Renovate's
  warning that it went ahead without one is lowered to info, which keeps
  it off the Dependency Dashboard. It opens a security update at once.
  It restates Renovate's `ignorePaths` without `**/test/**` and
  `**/tests/**`, so a dependency inside a test folder gets updates too. A
  repository that must keep one ignored lists it in its own `ignorePaths`,
  which replaces this list.
- `app.json` is for the repositories that build an image. It adds the
  FrankenPHP label and PR note, groups `dhi.io/dotnet` and
  `dhi.io/aspnetcore` so the .NET SDK and runtime move together, and holds
  their majors for Dependency Dashboard approval. A DHI Debian package pin
  still moves when DHI deletes the pinned build. The pin's own manager moves
  it to a newer build. When DHI renumbered the package so that only an older
  build is left, a second manager, which reads each pin in `Containerfile`
  and the template's layers again as the dependency type `dhi-rollback`,
  moves it back to that older build (`rollbackPrs`), in a pull request
  labelled `dhi-rollback`. One manager cannot do both, because with that
  setting a pin that has only newer builds left gets no pull request at all.
  When DHI serves both an older and a newer build, an app that groups its
  DHI packages, as Calibre does, first gets the older build and then, on
  Renovate's next run, the newer one. Ungrouped, both pull requests open: if
  the older build merges first, the other moves on to the newer build, and
  if the newer build merges first, Renovate closes the other. Every such pin
  in an app's `Containerfile` needs the app's own deb manager, or it only
  ever goes back. For a Python app, it groups the `dhi.io/python` runtime
  and `-dev` images, digests included, gives a Python package a repository's
  own regex manager pins the `build:` prefix, and keeps Renovate's
  `pip_requirements` and `pip-compile` managers off every file under
  `python/`, where the generated locks live, and under any `testdata/`
  folder, where a test's sample requirements file is never installed. For a
  Node app made from the template's Node layer, it puts `engines.node` in
  `app/package.json` in the "DHI Node" group, which the app's own rule gives
  its `dhi.io/node` images, held to the majors `engines.node` admits by the
  `renovate-bounds.json` the app's `divbast-pins` writes, as Seerr's is,
  holds a pnpm major for Dependency Dashboard approval, and has a pnpm or
  `engines.node` update run `go run ./cmd/divbast-pins`, which moves the
  Containerfile's pnpm pin, or the bounds file, with it. Its `dhi.io/node`
  rules name the template's layer alone, since other images build frontends
  on DHI's Node and follow its majors on their own. It also moves
  oci-image-template's Python and Node layers' own pins, under `layers/`,
  which no other repository has: the Python layer's `pins.txt` and
  `requirements.in`, each layer's toolchain packages, and, through each
  layer's own `divbast-pins` in the same pull request, the Python layer's
  locks and the Node layer's pnpm pin. divbast/ci's Renovate allows each of
  those commands.

## Using them

Every repository extends the default preset. An app repository extends the
app preset as well:

```json
{
  "extends": [
    "github>divbast/renovate-config",
    "github>divbast/renovate-config:app"
  ]
}
```

A repository keeps in its own `renovate.json` only what is specific to it,
such as the custom managers for its pinned inputs.

## Checks

`just validate` runs Renovate's own `renovate-config-validator --strict` over
the presets and this repository's `renovate.json`, in a pinned Renovate
image. `check-managers.js` then runs in the same image and fails when a
`matchManagers` value names no manager of that Renovate, which the validator
does not catch and Renovate itself ignores. The custom managers are accepted
by exact name, `custom.regex` and `custom.jsonata`, so `custom.regx` fails
like any other misspelling. The recipe also runs it over
`test/fixtures/bad-manager.json` and `test/fixtures/bad-custom-manager.json`
and requires each run to fail, naming the bad value, so the check cannot
quietly stop checking.

`just ci` adds the lint gates (pinact, zizmor, actionlint, ShellCheck and
`reuse lint`), which come from `divbast/ci`'s `common.just`. `just setup`
checks `divbast/ci` out into `.ci` at the commit the workflows pin and
installs the toolchain from `mise.toml`. The gates that call GitHub need a
fine-grained `GITHUB_TOKEN`; see
[ci's README](https://github.com/divbast/ci#local-github-token).

## Workflows

This repository calls the shared workflows in `divbast/ci`, all at one
pinned release:

- `ci.yml` runs ci's `lint.yml`, and a `validate` job of its own that runs the
  same validator as `just validate`. A `required` job needs both, and is the
  one check main's ruleset asks for.
- `renovate.yml` runs self-hosted Renovate for this repository alone. It
  merges its own pull requests only while the repository variable
  `RENOVATE_CONFIG_AUTOMERGE` is `enabled`.
- `stall.yml` fails each day that updates have stopped flowing: a Renovate
  pull request stuck, or Renovate silent.

Renovate moves every `divbast/ci` ref in one pull request, because ci's pin
check refuses workflows that name more than one commit. The preset puts
those refs in the `divbast/ci` group, and holds a new major of `divbast/ci`
for approval on the Dependency Dashboard. A major is minted by any commit in
ci that declares a `Breaking-change:` trailer; minor and patch releases keep
merging by themselves.

## Licence

BSD-2-Clause.
