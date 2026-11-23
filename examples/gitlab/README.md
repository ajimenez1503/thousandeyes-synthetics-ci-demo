# GitLab CI

Import or mirror this repository into a GitLab project. GitLab reads the root [`.gitlab-ci.yml`](../../.gitlab-ci.yml).

1. Provision a Linux shell runner with the official `te-synthetics` `1.0.0` bundle on `PATH`; see [CLI installation](../../README.md#cli-installation). Keep its `te-synthetics` and `thousandeyes` executables together. A container runner needs an image with the same bundle and a shell installed.
2. In **Settings > CI/CD > Variables**, add `TE_TOKEN` as a masked secret and add `TE_ACCOUNT_GROUP_ID`. If the token is protected, protect the default branch so the job can access it.
3. Run a pipeline on the default branch and start its manual **thousandeyes** job.
4. Inspect the job result and download its JSON/JUnit artifacts.

The manual job checks that the runner reports version `1.0.0`, then invokes `te-synthetics run-tests`. It uses `allow_failure: false`, so a failed runner command fails the job and blocks the pipeline. Reports use `artifacts: when: always`, including failed checks; GitLab does not upload these artifacts after a job timeout. See the [GitLab YAML reference](https://docs.gitlab.com/ci/yaml/).
