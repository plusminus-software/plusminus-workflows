# plusminus-workflows

Reusable GitHub Actions workflows shared by the Plusminus projects.

## `maven-central-release.yml`

Builds, tests and publishes Maven artifacts to Maven Central. It is a `workflow_call`
(reusable) workflow — other repositories call it instead of duplicating the release steps.

### Usage

```yaml
jobs:
  release:
    uses: plusminus-software/plusminus-workflows/.github/workflows/maven-central-release.yml@main
    with:
      java-version: "8"        # optional, default "21"
    secrets: inherit
```

### Inputs

| Input | Default | Description |
|---|---|---|
| `java-version` | `"21"` | Temurin JDK version used for the build |
| `module` | `""` | Release only this module (comma-separated). Empty = resolve automatically |
| `create-git-tag` | `true` | Tag the released versions after a successful deploy |
| `project-dir` | `"."` | Directory of the Maven project, relative to the repository root |

### Secrets

`MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`, `GPG_PRIVATE_KEY` and `GPG_PASSPHRASE`
are all required.

### Calling it

Serialize the calling runs, so two deploys never overlap:

```yaml
concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false
```

GitHub then cancels a run that is still queued when a newer one queues. Nothing is lost:
change detection compares with the last deployed commit (see below), so the newer run also
deploys what the cancelled one would have.

### What it does

1. **Resolves the target modules.** An explicit `module` input always wins. Otherwise, on a
   `push` it diffs against the last commit that was deployed successfully, which the
   `deployed/<branch>` tag marks, and releases only the projects that changed:
   - *reactor*: the reactor projects (nested modules included) that hold a changed file,
     **plus every project that depends on them**, because their published jars were built
     against the old code;
   - *standalone*: the top-level directories with a `pom.xml` that hold a changed file.

   It releases everything instead after a change to the root `pom.xml`, `.mvn/`, a file
   outside every module (inside or outside `project-dir`) or the calling release workflow;
   when there is no `deployed/<branch>` tag yet or it is not an ancestor of the pushed commit;
   and on any non-push trigger. Documentation (`*.md`), `LICENSE`, `.gitignore` and the other
   files under `.github/` do not count as changes. When nothing else changed, nothing is
   deployed.
2. **Plans the release.** Three repository layouts are supported: a *reactor* (root `pom.xml`
   with `<modules>`), a *single* project (root `pom.xml`, no modules) and *standalone* (no root
   `pom.xml`; every top-level directory with a `pom.xml` is its own project, released in
   alphabetical order so dependencies publish before their consumers).
3. **Picks the action per project.** `-SNAPSHOT` versions deploy on any trigger; release
   versions deploy — GPG-signed — only on a manual `workflow_dispatch` run, and the plan fails
   early if that exact version is already on Central.
4. **Builds, deploys, tags** the released versions (unless `create-git-tag: false`) and
   publishes a job summary. A reactor always builds and tests every module, even when it
   deploys only some of them. Once everything succeeded, it moves `deployed/<branch>` to the
   commit it ran on (not after a run limited by the `module` input).

## `claude.yml`

Answers a `@claude` mention in an issue or a pull request comment, and reviews a pull request
when it is opened. Pull requests from forks are not reviewed, because they get no secrets.

### Usage

```yaml
name: Claude

on:
  pull_request:
    types: [opened]
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  claude:
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    uses: plusminus-software/plusminus-workflows/.github/workflows/claude.yml@main
    secrets:
      token: ${{ secrets.<name of your secret> }}
```

The `permissions` block is required: a reusable workflow cannot have more permissions than the
job that calls it.

GitHub runs a comment-triggered workflow from the default branch, so the calling workflow does
nothing until it is on `main`.

### Inputs

| Input | Default | Description |
|---|---|---|
| `model` | `claude-opus-5` | Model used for answers and reviews |

### Secrets

`token` is required: a Claude Code OAuth token created with `claude setup-token`. Runs are paid
for by the Claude subscription that produced the token. The calling repository chooses the name
of its own secret and maps it to `token`.

### Requirements

The Claude GitHub app must be installed on the calling repository.
