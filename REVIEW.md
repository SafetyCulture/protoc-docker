# Review Guidelines

Review contract for `protoc-docker`, covering human reviews, AI review tools, and PR
self-review. Aligned with
[RFC131](https://safetyculture.atlassian.net/wiki/spaces/ENG/pages/5487952167) and
[RFC66](https://safetyculture.atlassian.net/wiki/spaces/ENG/pages/2881716914).

This is a Docker and shell repository: review guidance here covers Dockerfiles, build
scripts, and CI workflows, not application code.

## Review Contract

- AI-assisted and human-written changes meet the same standards. Review the change, not
  the author or tool that produced it.
- The PR author is responsible for addressing and resolving all CodeRabbit and Mitti AI
  Review comments before merge. Reply to incorrect findings instead of silently resolving
  them.
- Human approval from a code owner is required. Do not rely on a low-risk AI verdict or
  self-merge; AI checks stay advisory.
- Treat AI findings as untrusted suggestions: verify against the codebase and the
  invariants below before acting. Never paste secrets, customer data, or credentials
  into review comments or PR context.
- The images published here are build infrastructure for the whole organisation: changes
  to them need explicit scrutiny even when CI passes, because a broken or tampered image
  propagates to every downstream repo that generates code with it.

## Repository Shape

- One directory per published image: `protoc` (the base image) and
  `protoc-{go,java,node,swift,web,cpp}` (language toolchains layered on it).
- Each image directory contains a `Dockerfile`, a `build.sh` invoked from the Dockerfile
  where plugins are compiled from source, and a `version.txt` whose contents become the
  published image tag.
- `publish.sh` builds and pushes multi-arch images to `ghcr.io/safetyculture`; the
  Makefile wraps it for local builds.
- CI (`.github/workflows/build-protoc.yml`) builds and pushes every image on push,
  using `GITHUB_TOKEN` with `packages: write`.
- `docs/` holds migration notes; `README.md` documents usage and the release process.

## Invariants To Protect

### Image Versions And Consumer Impact

- These images are used by many repositories' proto generation. A version bump changes
  the generated code everywhere the image is used. Bumping a pinned tool version always
  changes downstream output; consumers must re-generate and review the diff.
- Every version bump must bump the image's `version.txt` together with the relevant
  pinned versions in its `Dockerfile`/`build.sh` (for example `S12_PROTO_VERSION` in
  `protoc-go/Dockerfile`). A Dockerfile change without a `version.txt` bump never
  ships; a `version.txt` bump without the Dockerfile change ships nothing new.
- Do not switch a pinned version to `latest` or a floating tag. Existing examples to
  flag: `go install ...@latest` in `protoc-go/build.sh` makes builds non-reproducible.

### Supply Chain

- Base images must be pinned (`FROM alpine:3.21`, `golang:1.26.4-alpine`,
  `ghcr.io/safetyculture/protoc:1.14.2`, `swift:5.2`, `bufbuild/buf:1.66.0`). Prefer
  digests over mutable tags. Flag new unpinned base images and EOL bases.
- Binaries and source fetched during build must be pinned to an exact release: the
  protoc release zip in `protoc/Dockerfile`, the grpc-java tarball, and the
  `git checkout <tag>` clones in the `build.sh` scripts. Verify downloads with a
  checksum or digest where the upstream provides one; flag new downloads without
  verification.
- Package installs (`apk add`, `apt-get install`, `npm install -g`) pull from distro or
  npm repositories at build time; keep them minimal and deliberate. `npm install -g`
  in `protoc-node/Dockerfile` is currently unpinned.

### publish.sh And Registry Credentials

- `publish.sh` pushes images to `ghcr.io/safetyculture` using credentials from CI
  (`GITHUB_TOKEN`). Changes to it — tagging logic, registry, platform matrix, credential
  handling — are high risk: a mistake publishes wrong or untrusted images that
  downstream builds then trust.
- The pre-release tag suffix (`-pre<timestamp>` when not building the default branch)
  must stay distinct from release tags so branch builds can never shadow a release.

### Build Scripts And Workflows

- `build.sh` scripts run inside the image build: check `set -e`/`errexit`, error
  handling on `curl`/`git clone`, and cleanup of build dependencies (`.build` virtual
  packages in apk) so images stay small and free of build toolchains.
- CI workflow changes can gain `packages: write` scope or publish from untested refs;
  treat permissions and trigger changes with suspicion.

## High-Risk Paths

Paths that keep needing an SME human review even under risk-based AI approval
([ARCH-591](https://safetyculture.atlassian.net/browse/ARCH-591)). Kept deliberately
narrow — everything else in the repo is low-risk by comparison.

- `*/Dockerfile` — defines what goes into every published image: base images, fetched
  binaries, and installed packages. Direct supply-chain exposure and downstream impact.
- `publish.sh` — builds and pushes every image to the registry; owns tagging and
  credential handling.
- `.github/workflows/**` — CI builds and pushes images with registry write permissions;
  a change here can publish images or expose secrets.

## What Not To Flag

- `docs/` and README wording, comment phrasing, and other markdown-only changes.
- Formatting covered by [.editorconfig](.editorconfig).
- Mechanical version-bump PRs that only update pinned versions and `version.txt`;
  verify the pairing and consumer impact instead of nitpicking the bump itself.
- Legacy untouched code (for example the EOL `ubuntu:16.04` builder stage in
  `protoc-java/Dockerfile`) unless the diff makes it unsafe — raise those as separate
  tickets, not PR blockers.
- Image size or multi-arch nits that do not affect correctness or security.

Prefer actionable findings with `file:line`, a concrete failure mode, and a suggested
fix. Mark supply-chain and consumer-impact issues clearly from non-blocking suggestions.

## PR Expectations

- Keep PRs small and scoped; a single concern per PR (see
  [CONTRIBUTING.md](CONTRIBUTING.md)).
- Use the Jira key in the branch and PR title (`[FG-1234] Description`) and follow
  [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md).
- For version bumps, state the consumer impact: which downstream repos re-generate
  code with this image and how they will be updated.
- Provide testing evidence: for image changes, a local `make <image>` /
  `docker build` run and, where practical, a comparison of generated output before and
  after the change.
- Docs- and config-only PRs must not touch runtime files (`Dockerfile`, `build.sh`,
  `publish.sh`, `version.txt`, workflows).

## AI Review Workflow

- **CodeRabbit** auto-reviews non-draft PRs using the org config plus this `REVIEW.md`.
  It does not review drafts: trigger `@coderabbitai review` on a draft when needed,
  check the effective config with `@coderabbitai configuration`, and use
  `@coderabbitai resume` if reviews pause after two pushes. Reply to incorrect findings
  and resolve threads.
- **Mitti AI Review** runs on the first push and posts a risk verdict. Treat the verdict
  as advisory; a LOW verdict never substitutes for human review of the high-risk paths
  above.
- **Local self-review**: before opening or updating a PR, review the diff against the
  invariants and this file (or run the CodeRabbit CLI/plugin if available). Fix findings
  before asking for human review.
- Bot summary comments are issue comments, not review threads. The PR checklist and
  reviewer must confirm they were addressed; review threads must be resolved before
  merge.

## Human Review Expectations

- Aim to give a first review within 24 hours. Opinions and nitpicks are non-blocking.
- Focus on supply-chain exposure, consumer impact of version changes, registry/publish
  behaviour, and workflow permissions. Pass to an SME if you are not qualified to
  review.
- Verify that AI review comments were addressed or explicitly rebutted; do not approve
  a PR that bypasses required checks.
