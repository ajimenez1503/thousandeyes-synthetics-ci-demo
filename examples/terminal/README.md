# Developer terminal

From the repository root, use Bash or Zsh with the official `te-synthetics` **1.0.0** bundle installed as described in the [main README](../../README.md#cli-installation). Keep both bundled executables together on `PATH`. Agent IDs and targets are already configured in the shared suite.

Confirm the runner version before loading credentials:

```sh
test "$(te-synthetics --version)" = 'te-synthetics version 1.0.0'
```

Load `TE_TOKEN` from your secret manager or enter it without echoing it:

```sh
read -rs TE_TOKEN
export TE_TOKEN
```

Set your account group and run the suite directly:

```sh
export TE_ACCOUNT_GROUP_ID='<account-group-id>'
TE_REPORT_DIR="$(mktemp -d)"

te-synthetics run-tests \
  --config thousandeyes-ci.json \
  --account-group-id "$TE_ACCOUNT_GROUP_ID" \
  --json-report "$TE_REPORT_DIR/results.json" \
  --junit-report "$TE_REPORT_DIR/results.xml"
```

The runner exits `0` when the blocking checks pass and nonzero for failures, execution errors, or incomplete results. The reports are in `$TE_REPORT_DIR`. Check the command's exit status before running another command if you are using it as a gate.

The same suite also runs through the official container used by Argo. The image currently requires GHCR authentication. Set `GHCR_USER` to a GitHub account with package access and load a personal access token (classic) with `read:packages` into `GHCR_TOKEN` from your secret manager. This GitHub token is separate from the ThousandEyes `TE_TOKEN` above. Authorize it for organization SSO if required.

```sh
TE_RUNNER_IMAGE='ghcr.io/thousandeyes/thousandeyes-synthetics-ci:1.0.0@sha256:2f40b04ac7c13d2c543f6fcc6bc3f89995336f68125241f2207c2a7aadb3e02e'
(
  set +x
  set -eu
  set -o pipefail
  printf '%s' "$GHCR_TOKEN" | docker login ghcr.io \
    --username "$GHCR_USER" --password-stdin
  docker run --rm --user "$(id -u):$(id -g)" -e TE_TOKEN \
    -v "$PWD/thousandeyes-ci.json:/config/thousandeyes-ci.json:ro" \
    "$TE_RUNNER_IMAGE" run-tests \
    --config /config/thousandeyes-ci.json \
    --account-group-id "$TE_ACCOUNT_GROUP_ID" --json
)
```

The image includes both executables and supports Linux AMD64 and ARM64. Its entry point is `te-synthetics`, so pass `run-tests` directly. The container command writes its report to stdout and preserves the runner's exit status.
