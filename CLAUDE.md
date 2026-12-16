# CLAUDE.md

Guidance for AI coding agents working in this repository.

## What this repository is

Docker images that bundle protoc and per-language plugins for SafetyCulture's proto
generation: a `protoc` base image plus `protoc-{go,java,node,swift,web,cpp}` toolchain
images. Each image directory has a `Dockerfile`, a `build.sh` (where plugins are built
from source), and a `version.txt` that becomes the published image tag. `publish.sh`
builds and pushes multi-arch images to `ghcr.io/safetyculture`; CI
(`.github/workflows/build-protoc.yml`) does the same on every push.

The images are consumed by many repositories for code generation: version bumps change
generated code everywhere.

## Working here

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for PR guidelines: small, single-concern PRs
  with clean commit history.
- See [README.md](README.md) for the build and release process.

## Code review

- Follow [REVIEW.md](REVIEW.md) for code review and PR self-review; it defines this
  repo's review invariants (version pinning and consumer impact, supply chain,
  publish.sh and registry credentials) and the high-risk paths that always need a
  human SME.
- Before opening a PR, review your own diff against REVIEW.md: is every fetched
  artifact pinned and verified, is every version bump paired with `version.txt`, does
  the change touch a high-risk path (`*/Dockerfile`, `publish.sh`,
  `.github/workflows/**`)? Fix findings before asking for human review.
- After the PR is open, address or explicitly rebut every CodeRabbit and Mitti AI
  Review comment and resolve review threads before merge.
- Use the Jira key in the branch and PR title (`[FG-1234] Description`) and follow
  [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md).
