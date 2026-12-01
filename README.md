# ThousandEyes synthetic CI demo

Run the same real ThousandEyes HTTP and TCP checks from your CI pipeline, deployment controller, or terminal. Every example uses [`thousandeyes-ci.json`](thousandeyes-ci.json). The GitHub workflow uses the published [ThousandEyes Synthetic CI Marketplace Action](https://github.com/marketplace/actions/thousandeyes-synthetic-ci).

| Platform | Example | Setup |
| --- | --- | --- |
| GitHub Actions | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | [Run below](#github-actions). |
| Jenkins | [`Jenkinsfile`](Jenkinsfile) | [Jenkins instructions](examples/jenkins/README.md). |
| GitLab CI | [`.gitlab-ci.yml`](.gitlab-ci.yml) | [GitLab instructions](examples/gitlab/README.md). |
| Developer terminal | [CLI commands](examples/terminal/README.md) | Install the CLI. |
| Argo CD | [PostSync Job](examples/argocd/post-sync-job.yaml) | [Argo CD instructions](examples/argocd/README.md). |
| Argo Rollouts | [AnalysisTemplate](examples/argo-rollouts/analysis-template.yaml) and [rollout step](examples/argo-rollouts/rollout-step.yaml) | [Rollouts instructions](examples/argo-rollouts/README.md). |

The GitHub Action wraps the portable `te-synthetics` runner. The terminal, Jenkins, GitLab, and Argo examples use the `1.0.0` runner directly or through its container. [ThousandEyes Synthetics CI `1.0.0` release](https://github.com/thousandeyes/thousandeyes-synthetics-ci/releases/tag/1.0.0)

This repository contains configuration examples and setup instructions, with no helper scripts, npm packages, or unit-test scaffolding.

## Shared settings

Provide these values in each platform's secret or variable settings:

| Setting | Purpose |
| --- | --- |
| `TE_TOKEN` | ThousandEyes API token; store as a secret. |
| `TE_ACCOUNT_GROUP_ID` | Account group in which to create instant tests. |

The token and account group ID stay in platform settings. Agent ID `66` is configured directly in both tests in `thousandeyes-ci.json`; edit the `agents` lists to use different agents. Each platform passes the account group through the CLI override. The CLI validates the suite before submitting tests.

Edit `thousandeyes-ci.json` to change targets and thresholds. The HTTP example expects `401` from an unauthenticated public API request. The TCP example checks port 443. Both use real measurements from the selected Cloud or Enterprise Agents.

Each execution creates instant tests and consumes applicable ThousandEyes units. The GitHub workflow runs on pushes to `main` and can also run manually. The Jenkins and GitLab examples run manually. Argo examples run when their sync or rollout reaches the configured hook or analysis step. Agents must reach the target; running a Job inside Kubernetes does not give remote agents access to a private Service. Use connected Enterprise Agents for private targets and a private repository for private configuration or reports.

## GitHub Actions

This repository already has its GitHub secret and account variables configured.

The workflow uses `thousandeyes/thousandeyes-synthetics-ci@2.0.0`. The Action automatically downloads and verifies the matching runner bundle, including its official ThousandEyes CLI backend. [ThousandEyes Synthetics CI `2.0.0` release](https://github.com/thousandeyes/thousandeyes-synthetics-ci/releases/tag/2.0.0)

1. Open **Actions > ThousandEyes checks > Run workflow**.
2. Choose `main` and select **Run workflow**.
3. Inspect the job summary and download **thousandeyes-results**.

The workflow preserves the runner's exit status and uploads JSON/JUnit reports even when checks fail. It runs directly from the shared suite, using the existing `TE_TOKEN` secret and `TE_ACCOUNT_GROUP_ID` variable.

## CLI installation

The terminal, Jenkins, and GitLab examples require the official `te-synthetics` **1.0.0** bundle on a Bash-compatible Linux/macOS host. GitLab's example assumes a provisioned Linux shell runner. A container executor needs a worker image with a shell and the complete bundle installed.

1. Download the matching archive and `te-synthetics_1.0.0_checksums.txt` from [release `1.0.0`](https://github.com/thousandeyes/thousandeyes-synthetics-ci/releases/tag/1.0.0). Archive names use `Linux` or `Darwin`, and `x86_64` or `arm64`.
2. Compute the archive's SHA-256 with `sha256sum <archive>` on Linux or `shasum -a 256 <archive>` on macOS. Compare it with the matching filename in the checksum manifest before extracting.
3. Extract the entire archive into a version-specific directory. Keep **both** `te-synthetics` and its bundled `thousandeyes` API backend together; the runner locates the backend beside itself. Add that directory to `PATH` for the terminal or CI worker.

For example, after downloading and verifying the Linux x86-64 archive, run:

```sh
TE_RUNNER_DIR="$HOME/.local/share/te-synthetics/1.0.0"
mkdir -p "$TE_RUNNER_DIR"
tar -xzf te-synthetics_1.0.0_Linux_x86_64.tar.gz -C "$TE_RUNNER_DIR"
export PATH="$TE_RUNNER_DIR:$PATH"
te-synthetics --version
```

The version output must be `te-synthetics version 1.0.0`. Jenkins and GitLab check this before submitting tests. The GitHub Action performs its own verified installation. Terminal Docker and Argo examples use the official image pinned by digest; see [Kubernetes setup](examples/kubernetes/README.md) for image access and pull authentication.

## Validation

The official `1.0.0` Action passed both real HTTP and TCP checks. [GitHub Actions run](https://github.com/ajimenez1503/thousandeyes-synthetics-ci-demo/actions/runs/45133377927)

The other platforms use the same suite. Local validation covered the commands, YAML, and embedded shell syntax for those examples.
