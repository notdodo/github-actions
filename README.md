# Reusable GitHub Actions

Collection of reusable workflows and custom actions designed to streamline automation.

![Alt](https://repobeats.axiom.co/api/embed/39be58fe920770fc61a415d2a67806ee014f7d82.svg "Repobeats analytics image")

## Available Workflows

| Workflow                                                                   | Major tag                  | Description                                                                                                                                    |
| -------------------------------------------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [`clean-branch-cache.yml`](.github/workflows/clean-branch-cache.yml)       | `cleanup-v0`               | Deletes the Actions caches of a closed Pull Request merge ref                                                                                  |
| [`docker-build-and-push.yml`](.github/workflows/docker-build-and-push.yml) | `docker-build-and-push-v0` | Builds a Dockerfile, scans it with [Trivy](https://trivy.dev/latest/), optionally pushes, attests (SBOM + provenance) and signs it with cosign |
| [`gitleaks.yml`](.github/workflows/gitleaks.yml)                           | `gitleaks-v0`              | Uses [Gitleaks](https://gitleaks.io/index.html) to scan the code for secrets                                                                   |
| [`go-ci.yml`](.github/workflows/go-ci.yml)                                 | `go-ci-v0`                 | Golang linting (golangci-lint), multi-platform build and test, dependency submission                                                           |
| [`go-security-scan.yml`](.github/workflows/go-security-scan.yml)           | `go-sec-v0`                | Golang security scanning with [gosec](https://github.com/securego/gosec) and SARIF upload                                                      |
| [`infra-security-scan.yml`](.github/workflows/infra-security-scan.yml)     | `infra-scan-v0`            | IaC scanning with [KICS](https://kics.io/) plus GitHub Actions analysis with actionlint and [zizmor](https://docs.zizmor.sh/)                  |
| [`pulumi-preview.yml`](.github/workflows/pulumi-preview.yml)               | `pulumi-v0`                | Runs `pulumi preview` with PR comments and OIDC authentication                                                                                 |
| [`pulumi-up.yml`](.github/workflows/pulumi-up.yml)                         | `pulumi-v0`                | Runs `pulumi up` for stack deployments with OIDC authentication                                                                                |
| [`python-ci.yml`](.github/workflows/python-ci.yml)                         | `python-ci-v0`             | Python linting and type checking for [Poetry](https://python-poetry.org/) or [uv](https://docs.astral.sh/uv/) projects                         |
| [`rust-ci.yml`](.github/workflows/rust-ci.yml)                             | `rust-ci-v0`               | Rust formatting, build, tests, clippy (SARIF) and optional AWS Lambda build/deploy                                                             |
| [`sast.yml`](.github/workflows/sast.yml)                                   | `sast-v0`                  | Runs [Semgrep](https://semgrep.dev/) and Dependency Review with SARIF upload                                                                   |
| [`terraform-ci.yml`](.github/workflows/terraform-ci.yml)                   | `terraform-ci-v0`          | Terraform fmt/validate/tflint/Trivy, SOPS-encrypted tfvars and plan output on Pull Requests                                                    |

## Available Actions

| Action                       | Major tag        | Description                                                                            |
| ---------------------------- | ---------------- | -------------------------------------------------------------------------------------- |
| [`auto-tagger`](auto-tagger) | `auto-tagger-v0` | Creates semver tags based on `[#major]`/`[#minor]`/`[#patch]`/`[#skip]` commit markers |

## Tagging

The repository is automatically tagged (one tag series per workflow) using [notdodo/auto-tagger](https://github.com/notdodo/github-actions/tree/main/auto-tagger).
Each workflow gets a full semver tag (e.g. `go-ci-v0.4.2`) and a moving major tag (e.g. `go-ci-v0`) that always points to the latest release of that major.

To increase a specific semver include in any of the commit messages:

- `[#major]`
- `[#minor]`
- `[#patch]`
- `[#skip]`

If no special string is used the default is `[#skip]`.

## Failing on findings

The scanning workflows (`docker-build-and-push`, `go-security-scan`, `infra-security-scan`, `rust-ci`, `sast`, `terraform-ci`) upload their SARIF results to code scanning first, then annotate the run with reviewdog.
The `fail-level` input (`none`, `any`, `info`, `warning`, `error`; default `error`) fails the job when reviewdog finds results at or above that level, so the job can be used as a required status check in a ruleset.
Use `fail-level: none` to report findings without failing the job.

## Usage examples

### Clean up cache

Required permissions: `actions: write`. Meant to be triggered on `pull_request: closed`.

```yaml
name: Cleanup caches by a branch
on:
  pull_request:
    types:
      - closed

jobs:
  cleanup:
    permissions:
      actions: write
    uses: notdodo/github-actions/.github/workflows/clean-branch-cache.yml@cleanup-v0
```

### Gitleaks

Required permissions: `contents: read`, `pull-requests: write`. PR comments only work when called on `pull_request`. Skipped for `dependabot[bot]`.

| Input              | Type   | Default  | Description                 |
| ------------------ | ------ | -------- | --------------------------- |
| `gitleaks-version` | string | `latest` | Gitleaks version to install |

```yaml
name: Gitleaks
on:
  pull_request:

jobs:
  gitleaks:
    permissions:
      contents: read
      pull-requests: write
    uses: notdodo/github-actions/.github/workflows/gitleaks.yml@gitleaks-v0
```

### Go CI

Required permissions: `contents: write` (dependency submission), `checks: write`.

| Input                   | Type                | Default                                             | Description                                           |
| ----------------------- | ------------------- | --------------------------------------------------- | ----------------------------------------------------- |
| `matrix-platforms`      | string (JSON array) | `["ubuntu-latest","macos-latest","windows-latest"]` | Runners used for build and test                       |
| `dependency-submission` | boolean             | `true`                                              | Submit Go dependencies to the GitHub dependency graph |

```yaml
name: Go CI
on:
  push:
    branches:
      - main
  pull_request:

jobs:
  go-ci:
    permissions:
      contents: write
      checks: write
    uses: notdodo/github-actions/.github/workflows/go-ci.yml@go-ci-v0
    with:
      matrix-platforms: '["ubuntu-latest"]'
      working-directory: .
```

### Go Security Scan

Required permissions: `contents: read`, `security-events: write`.

```yaml
name: Go Security Scan
on:
  pull_request:

jobs:
  gosec:
    permissions:
      contents: read
      security-events: write
    uses: notdodo/github-actions/.github/workflows/go-security-scan.yml@go-sec-v0
```

### Infrastructure Security Scan

Required permissions: `contents: read`, `pull-requests: write`, `security-events: write`.

The `zizmor` job downloads the shared [`zizmor.yml`](zizmor.yml) configuration from this repository.

| Input             | Type    | Default | Description                               |
| ----------------- | ------- | ------- | ----------------------------------------- |
| `enable-comments` | boolean | `true`  | Let KICS comment results on Pull Requests |

```yaml
name: Infrastructure Security Scan
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

concurrency:
  group: your-repo-kics-${{ github.ref }}
  cancel-in-progress: true

jobs:
  infra-security-scan:
    permissions:
      contents: read
      pull-requests: write
      security-events: write
    uses: notdodo/github-actions/.github/workflows/infra-security-scan.yml@infra-scan-v0
```

### SAST

Required permissions: `contents: read`, `pull-requests: write`, `security-events: write`. Only runs when the repository owner is `notdodo`.

When `semgrep_app_token` is set the scan runs with `semgrep ci` (Semgrep AppSec Platform rules), otherwise with `semgrep scan --config=auto`.
On `pull_request` events (with `upload-sarif: true`) the [Dependency Review](https://github.com/actions/dependency-review-action) action also runs and fails on `moderate` or higher.

| Secret              | Required | Description                   |
| ------------------- | -------- | ----------------------------- |
| `semgrep_app_token` | no       | Semgrep AppSec Platform token |

```yaml
name: SAST
on:
  pull_request:

jobs:
  sast:
    permissions:
      contents: read
      pull-requests: write
      security-events: write
    uses: notdodo/github-actions/.github/workflows/sast.yml@sast-v0
    secrets:
      semgrep_app_token: ${{ secrets.SEMGREP_APP_TOKEN }}
```

### Pulumi Preview / Pulumi Up

Required permissions: `contents: read`, `id-token: write` (plus `pull-requests: write` for preview comments).

Both workflows install dependencies with Poetry (when `poetry.lock` exists) or uv (when `uv.lock` exists), log in to Pulumi Cloud via OIDC ([pulumi/auth-actions](https://github.com/pulumi/auth-actions)) and, if `aws-role` is set, assume the AWS role via OIDC and load secrets from AWS Secrets Manager.

| Input                 | Type   | Default     | Description                                                                                                                                        |
| --------------------- | ------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `stack-name`          | string | `''`        | Fully qualified Pulumi stack (`org/project/stack`)                                                                                                 |
| `python-version`      | string | `3.13`      | Python version                                                                                                                                     |
| `poetry-version`      | string | `latest`    | Poetry version (Poetry projects only)                                                                                                              |
| `aws-role`            | string | `''`        | AWS IAM role ARN to assume via OIDC                                                                                                                |
| `aws-region`          | string | `eu-west-1` | AWS region                                                                                                                                         |
| `aws-secrets-mapping` | string | `''`        | `secret-ids` passed to [aws-secretsmanager-get-secrets](https://github.com/aws-actions/aws-secretsmanager-get-secrets) (e.g. `ENV_NAME,secret-id`) |

```yaml
name: Pulumi Preview
on:
  pull_request:
    branches:
      - main

jobs:
  pulumi-preview:
    permissions:
      contents: read
      pull-requests: write
      id-token: write
    uses: notdodo/github-actions/.github/workflows/pulumi-preview.yml@pulumi-v0
    with:
      stack-name: notdodo/my-project/dev
      working-directory: infra
      aws-role: arn:aws:iam::123456789012:role/github-actions-pulumi-preview
      aws-region: eu-west-1
```

```yaml
name: Pulumi Up
on:
  push:
    branches:
      - main

jobs:
  pulumi-up:
    permissions:
      contents: read
      id-token: write
    uses: notdodo/github-actions/.github/workflows/pulumi-up.yml@pulumi-v0
    with:
      stack-name: notdodo/my-project/prod
      working-directory: infra
      aws-role: arn:aws:iam::123456789012:role/github-actions-pulumi-up
      aws-region: eu-west-1
      environment: production
```

### Python CI

Required permissions: `contents: read`.

Works with Poetry (`poetry.lock`) or uv (`uv.lock`) projects. The project must provide a [Taskfile](https://taskfile.dev/) with the `format-check`, `lint` and `type-check` tasks.

| Input            | Type   | Default  | Description                           |
| ---------------- | ------ | -------- | ------------------------------------- |
| `python-version` | string | `3.13`   | Python version                        |
| `poetry-version` | string | `latest` | Poetry version (Poetry projects only) |

```yaml
name: Python CI
on:
  push:
    branches:
      - main
    paths:
      - my-workdir/**
  pull_request:
    paths:
      - my-workdir/**
      - .github/workflows/my-python-ci.yml

concurrency:
  group: your-repo-python-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  python-ci:
    permissions:
      contents: read
    uses: notdodo/github-actions/.github/workflows/python-ci.yml@python-ci-v0
    with:
      python-version: "3.13"
      working-directory: my-workdir
```

### Rust CI

Required permissions: `contents: read`, `security-events: write` (plus `id-token: write` for Lambda deploys).

Runs two parallel jobs:

- **Build and test**: `cargo test --no-run` then `cargo test` (one compilation shared by build and tests)
- **Format and clippy**: `cargo fmt --all -- --check` and `cargo clippy --all-targets --all-features`, with results converted to SARIF ([clippy-sarif](https://github.com/psastras/sarif-rs)) and reported through reviewdog and code scanning

Clippy lint levels are configured by the project itself, using the [`[lints]` table](https://doc.rust-lang.org/cargo/reference/manifest.html#the-lints-section) in `Cargo.toml` or a `clippy.toml`.

When `build-lambda` or `deploy-lambda` is set, the Lambda is built in release mode (and deployed) with [cargo-lambda](https://www.cargo-lambda.info/) after both jobs succeed.

Tools (`clippy-sarif`, `sarif-fmt`, `cargo-lambda`) are installed as prebuilt binaries with [taiki-e/install-action](https://github.com/taiki-e/install-action). The Rust cache is saved only on the default branch: Pull Requests reuse it without creating their own caches.

| Input           | Type    | Default     | Description                                                 |
| --------------- | ------- | ----------- | ----------------------------------------------------------- |
| `rust-version`  | string  | `stable`    | Rust toolchain                                              |
| `build-lambda`  | boolean | `false`     | Build the project with `cargo lambda build`                 |
| `deploy-lambda` | boolean | `false`     | Build and deploy with `cargo lambda deploy`                 |
| `lambda-arch`   | string  | `x86_64`    | Lambda architecture: `x86_64` or `arm64`                    |
| `binary-name`   | string  | `''`        | Binary to deploy (`--binary-name`), all binaries when empty |
| `aws-role`      | string  | `''`        | AWS IAM role ARN to assume via OIDC                         |
| `aws-region`    | string  | `eu-west-1` | AWS region                                                  |

```yaml
name: Rust CI
on:
  push:
    branches:
      - main
  pull_request:

jobs:
  rust-ci:
    permissions:
      contents: read
      id-token: write
      security-events: write
    uses: notdodo/github-actions/.github/workflows/rust-ci.yml@rust-ci-v0
    with:
      deploy-lambda: ${{ github.ref == 'refs/heads/main' }}
      lambda-arch: arm64
      aws-role: arn:aws:iam::123456789012:role/github-actions-lambda-deploy
```

### Terraform CI

Required permissions: `contents: read`, `pull-requests: write`, `security-events: write`, `id-token: write`.

Runs `terraform fmt -check`, `init`, `validate`, [tflint](https://github.com/terraform-linters/tflint) and a Trivy config scan, then posts (or updates) the `terraform plan` output as a PR comment.
Encrypted tfvars are decrypted with [SOPS](https://github.com/getsops/sops) using an age key before running Terraform.

| Input                   | Type   | Default                  | Description                                                         |
| ----------------------- | ------ | ------------------------ | ------------------------------------------------------------------- |
| `aws-role`              | string | `''`                     | AWS IAM role ARN to assume via OIDC                                 |
| `aws-region`            | string | `eu-west-1`              | AWS region                                                          |
| `sops-encrypted-tfvars` | string | `./terraform.tfvars.enc` | Path of the SOPS-encrypted tfvars (relative to `working-directory`) |
| `sops-plaintext-tfvars` | string | `./terraform.tfvars`     | Path where the decrypted tfvars are written                         |

| Secret         | Required | Description                                        |
| -------------- | -------- | -------------------------------------------------- |
| `sops-age-key` | no       | Age private key used by SOPS to decrypt the tfvars |

```yaml
name: Terraform CI
on:
  pull_request:

jobs:
  terraform-ci:
    permissions:
      contents: read
      pull-requests: write
      security-events: write
      id-token: write
    uses: notdodo/github-actions/.github/workflows/terraform-ci.yml@terraform-ci-v0
    with:
      working-directory: terraform
      aws-role: arn:aws:iam::123456789012:role/github-actions-terraform
    secrets:
      sops-age-key: ${{ secrets.SOPS_AGE_KEY }}
```

### Docker build and push

Required permissions: `artifact-metadata: write`, `attestations: write`, `contents: read`, `id-token: write`, `packages: write`, `security-events: write`.

With `push: false` the image is only built locally (as `localimage:<sha>`) and scanned. With `push: true` the image is pushed, scanned, an SBOM and provenance attestation are generated, and the image is signed with cosign.

| Input             | Type    | Default                     | Description                                                                               |
| ----------------- | ------- | --------------------------- | ----------------------------------------------------------------------------------------- |
| `image`           | string  | **required**                | Image name (e.g. `notdodo/my-app`)                                                        |
| `registry`        | string  | `''`                        | Registry host (e.g. `ghcr.io`)                                                            |
| `push`            | boolean | `false`                     | Push the image to the registry                                                            |
| `dockerfile`      | string  | `Dockerfile`                | Dockerfile path relative to `working-directory`                                           |
| `platforms`       | string  | `linux/amd64,linux/arm64`   | Target platforms                                                                          |
| `tags`            | string  | schedule/branch/tag/pr refs | [docker/metadata-action](https://github.com/docker/metadata-action#tags-input) `tags`     |
| `flavor`          | string  | `latest=auto`               | [docker/metadata-action](https://github.com/docker/metadata-action#flavor-input) `flavor` |
| `scan-image`      | boolean | `true`                      | Scan the image with Trivy                                                                 |
| `trivy-severity`  | string  | `CRITICAL,HIGH`             | Severities reported by Trivy                                                              |
| `trivy-vuln-type` | string  | `os,library`                | Vulnerability types reported by Trivy                                                     |
| `sign-image`      | boolean | `true`                      | Sign the pushed image with cosign (keyless)                                               |

| Secret              | Required          | Description             |
| ------------------- | ----------------- | ----------------------- |
| `registry-username` | when `push: true` | Registry username       |
| `registry-password` | when `push: true` | Registry password/token |

```yaml
name: "Docker image builder and publisher"

on:
  push:
    tags:
      - "new-version-v[0-9]+.[0-9]+.[0-9]+"

jobs:
  build-push-docker-image:
    permissions:
      artifact-metadata: write
      attestations: write
      contents: read
      id-token: write
      packages: write
      security-events: write
    uses: notdodo/github-actions/.github/workflows/docker-build-and-push.yml@docker-build-and-push-v0
    with:
      image: notdodo/my-app
      platforms: linux/amd64
      push: true
      registry: ghcr.io
      working-directory: .
      tags: |
        type=match,pattern=new-version-v(.*),group=1
    secrets:
      registry-username: notdodo
      registry-password: ${{ secrets.GITHUB_TOKEN }}
```

By default, this workflow signs pushed images with cosign (`sign-image: true`) using the reusable workflow identity (the certificate identity belongs to the reusable workflow reference).

To skip signing in the reusable workflow:

```yaml
jobs:
  build-push-docker-image:
    uses: notdodo/github-actions/.github/workflows/docker-build-and-push.yml@docker-build-and-push-v0
    with:
      image: notdodo/my-app
      push: true
      registry: ghcr.io
      sign-image: false
    secrets:
      registry-username: notdodo
      registry-password: ${{ secrets.GITHUB_TOKEN }}
```

When used as a reusable workflow, these job outputs are available to the caller:

- `image_name`: `<registry>/<image>`
- `image_digest`: pushed digest (`sha256:...`), empty when `push: false`
- `image_ref`: immutable image reference (`<registry>/<image>@<digest>`), empty when `push: false`
- `local_image_ref`: local image reference (`localimage:<sha>`), only set when `push: false`

Example: sign in the caller workflow instead of the reusable workflow.

```yaml
name: Docker Build, Then Sign in Caller
on:
  push:
    branches: [main]

jobs:
  build-image:
    permissions:
      artifact-metadata: write
      attestations: write
      contents: read
      id-token: write
      packages: write
      security-events: write
    uses: notdodo/github-actions/.github/workflows/docker-build-and-push.yml@docker-build-and-push-v0
    with:
      image: notdodo/my-app
      push: true
      registry: ghcr.io
      sign-image: false
    secrets:
      registry-username: notdodo
      registry-password: ${{ secrets.GITHUB_TOKEN }}

  sign-image:
    needs: [build-image]
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
      packages: write
    steps:
      - uses: sigstore/cosign-installer@v4.0.0
      - name: Sign and verify
        env:
          COSIGN_YES: "true"
          IMAGE_REF: ${{ needs.build-image.outputs.image_ref }}
          CERT_OIDC_ISSUER: https://token.actions.githubusercontent.com
          CERT_IDENTITY: ${{ format('https://github.com/{0}', github.workflow_ref) }}
        run: |
          cosign sign "${IMAGE_REF}"
          cosign verify \
            --certificate-identity "${CERT_IDENTITY}" \
            --certificate-oidc-issuer "${CERT_OIDC_ISSUER}" \
            "${IMAGE_REF}"
```

### Auto tagger

Required permissions: `contents: write`.

| Input                   | Default      | Description                                                                   |
| ----------------------- | ------------ | ----------------------------------------------------------------------------- |
| `github_token`          | **required** | Token used to create the tags                                                 |
| `bind_to_major`         | `false`      | Also create/move a major-only tag (e.g. `v1`) to the latest full tag          |
| `default_bump_strategy` | `skip`       | Bump used when no `[#...]` marker is found: `major`, `minor`, `patch`, `skip` |
| `default_branch`        | `main`       | Branch the tag is bound to                                                    |
| `path`                  | `.`          | Only consider commits touching this path (useful for monorepos)               |
| `prefix`                | `v`          | Tag prefix                                                                    |
| `suffix`                | `''`         | Tag suffix                                                                    |
| `dry_run`               | `false`      | Compute the tag without creating it                                           |

```yaml
name: auto-tagger
on:
  push:
    branches:
      - main

jobs:
  auto-tagger:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Run action
        uses: notdodo/github-actions/auto-tagger@auto-tagger-v0
        with:
          bind_to_major: true
          default_bump_strategy: skip
          default_branch: main
          prefix: test-v
          github_token: ${{ secrets.GITHUB_TOKEN }}
          dry_run: false
```
