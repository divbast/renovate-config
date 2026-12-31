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
  GitHub Actions, configuration migration PRs, pinned dev dependencies and
  the dashboard list of abandoned dependencies. It switches off
  best-practices's 3 day hold on npm packages, with `ignorePresets`, so
  there is no Renovate hold apart from divbast/pisati's. It lifts
  Renovate's hourly and concurrent PR limits, so a repository with
  many pending updates is not held back, rebases a pull request only when
  it conflicts (the merge queue tests each one on the latest main, so being
  behind is no reason to rebuild; `divbast/pisati` keeps rebasing on every
  move of main until it has a queue), refreshes lock files on Mondays
  and Tuesdays and adds those PRs to the merge queue by itself, and
  it carries four regex managers for build tools that no default manager
  reads in workflows: the BuildKit image (`image=moby/buildkit:v...@sha256:`),
  the SBOM scanner (`generator=docker/buildkit-syft-scanner:...@sha256:`),
  the rehearsal registry (a `docker run ... registry:...@sha256:` line under
  a `# renovate: registry` marker) and `MISE_VERSION` (under a
  `# renovate: datasource=github-releases depName=jdx/mise` marker). It
  takes every release at once, with no hold, apart from divbast/pisati,
  which holds every release of outside code for 3 days before
  proposing it, so a bad or pulled release has time to be found first. It
  never holds divbast's own (`divbast/**`, `github.com/divbast/**` and
  `ghcr.io/divbast/**`) or DHI's index date, and an update Renovate cannot
  date, such as a rebuilt digest on a registry that gives no timestamp, is
  not held. Renovate's warning that it went ahead without one is lowered to
  info, which keeps it off the Dependency Dashboard. It looks up every mise
  `aqua:` tool by GitHub release, so a tag without a release, or whose
  assets are not uploaded yet, is never proposed; trivy keeps its Docker
  Hub lookup and jq its tag prefix. It opens a security update at once.
  It runs `go mod tidy` after each Go module update (`gomodTidy`), so `go.sum`
  keeps no line only the old version needed.
  It restates Renovate's `ignorePaths` without `**/test/**` and
  `**/tests/**`, so a dependency inside a test folder gets updates too. A
  repository that must keep one ignored lists it in its own `ignorePaths`,
  which replaces this list.

  Minor, patch and digest updates are grouped by area into three pull
  requests per repository, so each gets one CI run and a failure stays
  inside its area: `toolchain` (mise, composer, Go modules, npm), `workflow
  pins` (GitHub Actions and the other pins workflows carry, with the build
  tools the shared regex managers pin) and `build inputs` (Dockerfile images
  and Python project dependencies). A new Go minor or major on the go line
  keeps its own `go directive` group, since it waits for approval and must
  not hold the toolchain. A major keeps its own pull request. A
  repository's own upstream inputs, lock file maintenance and every group a
  later rule names, such as the DHI packages, are not part of these three.
  `divbast/pisati` is not grouped yet.

  It also moves what an image's `apt.toml` names, wherever a repository
  has one, so it carries these for every repository, not only apps: the
  Debian packages in each stage's `packages` and `nodeps` lists, looked up
  in Docker Hardened Images' own repository; the images on its `image`,
  `status_image` and `overlay` lines, which land in the same pull request
  as the Containerfile `FROM` they must equal, since both have the image's
  name; and the `[index]` date, from a `dhi-index` datasource that reads
  the `Date:` of DHI's `InRelease` file and proposes a new date at most
  once a day. All DHI packages, the index date and the `dhi.io/python`
  images, in a Containerfile and in `apt.toml` alike, move in one "DHI
  images and packages" pull request, since `apt.toml` pins roots that its
  images also carry, and a pull request that moved only the roots or only
  the images could not pass until the other merged; the lock is then
  resolved once on the whole set. Majors come too, since a package listed
  beside the `-dev` package that needs its exact version must move with
  it; a repository caps a major with its own `allowedVersions`, on both.
  A DHI Node major alone has a branch of its own, `major-dhi-node`, so a
  repository can hold it for approval without holding the rest.
  A repository whose `apt.toml` names another DHI image family puts that
  family in the same group with its own rule. Each package is
  read a second time, as the dependency type `dhi-rollback`, which only
  proposes going back to an older build, labelled `dhi-rollback`, for when
  DHI renumbers a package so that only an older build is left; the first
  reading keeps proposing newer builds, which one manager cannot do both
  ways. Any update to a root `apt.toml` runs `go run
  ./cmd/divbast-ci-checkout` and then `go -C .ci run
  ./cmd/divbast-apt-lock -C ..` in the same pull request, which writes
  `apt.lock.json` again, and in `apt.toml` the version of a root that an
  update left empty; divbast/ci's Renovate allows both.
- `app.json` is for the repositories that build an image. It adds the
  FrankenPHP label and PR note, groups a major of
  `dhi.io/dotnet` and `dhi.io/aspnetcore` so the .NET SDK and runtime move
  together, and holds that major for Dependency Dashboard approval. Their
  patches and rebuilds move on their own, since an app builds with
  `TargetLatestRuntimePatch` off. For a Python app, it
  gives a Python package a repository's own regex manager pins the `build:`
  prefix, and keeps Renovate's `pip_requirements` and `pip-compile`
  managers off every file under `python/`, where the generated locks live,
  and under any `testdata/` folder, where a test's sample requirements file
  is never installed. For a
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
  which no other repository has. The Python layer is a uv project:
  Renovate's `pep621` manager moves its `uv.lock` within the ranges of its
  generated `pyproject.toml`, never a range (`rangeStrategy`
  `in-range-only`), and lock file maintenance runs `uv lock --upgrade`; a
  new DHI Python in the layer is handled by a rule in the template's own
  `renovate.json`, not here: it runs the layer's `divbast-pins`, which moves
  `pyproject.toml`, `uv.lock` and `ty.toml` with it. This preset only takes
  the Python a `mise.toml` pins along in the "DHI images and packages"
  group. A `pep621` update that
  would rewrite a range, which only a security update can propose, since
  its own range strategy overrides `in-range-only`, is dropped: the
  generated range belongs to `python/sources.toml`, which a person
  changes. uv in `mise.toml` and
  the uv image share the group "uv". The
  Node layer's `divbast-pins` moves its pnpm pin in the same pull request
  as a new pnpm. divbast/ci's Renovate allows each of those commands.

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
  same validator as `just validate`, on every pull request and in the merge
  queue. A `required` job needs both, and is the one check main's ruleset
  asks for. A merge to main starts no run.
- `renovate.yml` runs self-hosted Renovate for this repository alone. It
  adds its green pull requests to the merge queue only while the repository
  variable `RENOVATE_CONFIG_AUTOMERGE` is `enabled`.
- `stall.yml` fails each day that updates have stopped flowing: a Renovate
  pull request stuck, or Renovate silent.

Renovate moves every `divbast/ci` ref in one pull request, because ci's pin
check refuses workflows that name more than one commit. The preset puts
those refs in the `divbast/ci` group, and holds a new major of `divbast/ci`
for approval on the Dependency Dashboard. A minor or patch of `divbast/ci`
joins `workflow pins`, which also moves every ref in one commit. A major is
minted by any commit in ci that declares a `Breaking-change:` trailer;
minor and patch releases keep merging by themselves.

## Licence

BSD-2-Clause.
