Repo-specific companion to **[Release Process](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Release-Process)**, which has the
branch model, squash rules, CHANGELOG format, semver guide and tagging convention. Read
that first; this page only records what is different here.

| | |
| --- | --- |
| Branches | `develop` (default), `main` |
| Release branch form | **`release/<version>`** (slash) — e.g. `release/1.30.0` |
| Tag form | `v1.30.0` |
| Latest release | v1.30.0 |
| Version source of truth | `server/build.gradle` → `archiveVersion` |
| Published as | Docker images to `hub.ncsa.illinois.edu/incore/*` |
| CI publish trigger | push to `develop` / `release/*` / `main` |

## This repo uses the slash form

Unlike most IN-CORE repos, release branches here are **`release/1.30.0`**, not
`release-1.30.0`. This is load-bearing: `.github/workflows/ci.yml` checks

```bash
if [[ $GITHUB_REF =~ "release/" ]]; then BRANCH="release"; fi
```

A branch named `release-1.31.0` would be treated as an ordinary feature branch and its
images tagged `testing` instead of `1.31.0-rc`. Keep using the slash here.

## Docker tags by branch

| Branch | Image tags |
| --- | --- |
| `develop` | `develop` |
| `release/1.30.0` | `1.30.0-rc` |
| `main` | `latest`, `1.30.0`, `1.30`, `1` |
| PR | `PR-<number>` |

The cascading tags on `main` mean a deployment pinned to `1.30` picks up patch releases.

Six images are built and pushed: `data-jetty`, `dfr3-jetty`, `hazard-jetty`,
`space-jetty`, `semantics-jetty`, `project-jetty`.

## Semantic versioning here

The public interface is the **REST API** documented in the Swagger reference.

- Removing an endpoint, removing a response field, or changing a response shape → MAJOR
- New endpoint, new optional field or parameter → MINOR
- Bug fix with no API change → PATCH

`incore-ui`, `incore-studio` and `pyincore` all consume this API. A MAJOR bump needs coordinated releases across all of them.

## Before releasing

```bash
cd server
./gradlew clean
./gradlew assemble
./gradlew test
```

`clean` first is not optional after a dependency change — Gradle will otherwise reuse
stale output. Requires JDK 11.

Also bump `archiveVersion` in `server/build.gradle`; both the CI tag logic and
`release.sh` read it from there.

## Watch out

- The `restapi` Swagger version in `incore-docs` (`restapi/data.json`) should be bumped to match when the API changes.