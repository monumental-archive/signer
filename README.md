# signer

<!-- badges:begin -->
[![ci](https://github.com/monumental-archive/signer/actions/workflows/ci.yml/badge.svg)](https://github.com/monumental-archive/signer/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/monumental-archive/signer/badge)](https://scorecard.dev/viewer/?uri=github.com/monumental-archive/signer)
[![SLSA source](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmonumental-archive%2Fsigner%2Flevels%2Fsigner%2Fsource.shield.json)](https://raw.githubusercontent.com/monumental-archive/signer/levels/signer/source.report.json)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16737/badge)](https://www.bestpractices.dev/projects/16737)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/16737/baseline)](https://www.bestpractices.dev/projects/16737)
[![REUSE status](https://api.reuse.software/badge/github.com/monumental-archive/signer)](https://api.reuse.software/info/github.com/monumental-archive/signer)
[![license](https://img.shields.io/badge/license-0BSD-blue)](LICENSES/)
[![fair-software](https://img.shields.io/badge/fair--software.eu-%E2%97%8F%20%E2%97%8F%20%E2%97%8B%20%E2%97%8B%20%E2%97%8F-orange)](https://fair-software.eu)
<!-- badges:end -->

The org's signing identity, and nothing else.

This repository holds one job: receive artifact digests from a caller and
sign them. It runs **no caller-supplied code** — no checkout of any
repository, no caller scripts, no build. That is the whole reason it exists
as a separate repository, and the whole reason the org's provenance means
anything.

## Why it is separate

SLSA provenance records a `builder.id`, which the [GitHub Actions
buildType](https://github.com/actions/buildtypes) defines as *the entity
that generated the provenance* — the workflow that assembled and signed it,
not the one that compiled the bytes. When signing happens inside a reusable
workflow, that workflow becomes the `builder.id`.

So every artifact the org publishes will name a workflow **here** as its
builder, and consumers verify against that identity rather than against the
repository that built the bytes.

SLSA Build L3 requires that the signing identity be unreachable from
user-defined build steps. A repository that both signs and runs caller code
cannot offer that. Hence the split: builds live in the shared workflows in
[`.github`](https://github.com/monumental-archive/.github), signing lives
here.

## The name is now permanent

`job_workflow_ref` becomes the Fulcio certificate identity of every artifact
the org ships, and Sigstore is append-only. Renaming this repository or
moving its signing workflow breaks verification for everything previously
published, unfixably.

It was renamed from `trusted-builder` before anything was published, because
that name described a builder and this repository has never built anything.
That window is closed.

## What lives here

One signing workflow, [`sign.yml`](.github/workflows/sign.yml). It is the
only workflow here that another repository can call, and the only one
that signs on a caller's behalf.

The other ten workflows are the org's own stubs, and none of them can be
called from another repository:

- [`ci.yml`](.github/workflows/ci.yml): the org CI gate on pull
  requests, pushes to `main` and the merge queue.
- [`dependencies.yml`](.github/workflows/dependencies.yml): the
  dependencies and pins, held to the live advisory feed and registries,
  and the lock a pull request that moves a pin needs.
- [`deep-tests.yml`](.github/workflows/deep-tests.yml): fuzz targets,
  coverage floors and random-seed properties.
- [`public-api.yml`](.github/workflows/public-api.yml): the public API
  against the latest published release.
- [`records.yml`](.github/workflows/records.yml): links, the best
  practices entry and the regression-test report.
- [`own-audits.yml`](.github/workflows/own-audits.yml): this
  repository's own `audit:*` tasks.
- [`dependency-review.yml`](.github/workflows/dependency-review.yml):
  dependency review on pull requests.
- [`level.yml`](.github/workflows/level.yml): measures this repository's
  SLSA levels and publishes them to its `levels` branch.
- [`scorecard.yml`](.github/workflows/scorecard.yml): OpenSSF Scorecard,
  which signs its own result for the public API.
- [`source-attest.yml`](.github/workflows/source-attest.yml): signs the
  source provenance of this repository's own commits.

The last two sign only facts about this repository, under their own
workflow identities, never anything a caller hands them.

A change to the set of files in this repository is a design event, not
housekeeping.

`sign.yml` takes exactly one subject shape per call — a `sha256sum`
manifest for file artifacts, or a name-plus-digest pair for an OCI image —
delivered as declared input values, never through the artifact store. It
holds `id-token: write`, `attestations: write` and
`artifact-metadata: write`, and never `contents: write`: a signer that can
publish is a signer that can be made to publish.

Beyond build provenance it signs **allowlisted predicate claims** (OpenVEX
today): the case statement in its validate step
is the org's entire signing surface, enumerable by reading the one file,
and growing it is a reviewed change here. Every claim type verifies
against the same identity; consumers vary only `--predicate-type`.

The full canon — orchestration, ordering, the stranger's verification
one-liners — is `docs/release.md` and `docs/runbook.md` in
[`.github`](https://github.com/monumental-archive/.github); the design
history is issues #28 and #107 there.
