# Shared Kubernetes setup

Argo CD and Argo Rollouts run `te-synthetics run-tests` inside a Kubernetes Job, using the official `1.0.0` container. Configure the resources in an existing demo namespace. These commands prepare resources and do not themselves create ThousandEyes instant tests.

## Use the published runner image

Both examples pin the official Linux AMD64/ARM64 image by version and digest:

```sh
export TE_RUNNER_IMAGE='ghcr.io/thousandeyes/thousandeyes-synthetics-ci:1.0.0@sha256:2f40b04ac7c13d2c543f6fcc6bc3f89995336f68125241f2207c2a7aadb3e02e'
```

The image includes the runner and its official ThousandEyes CLI backend. Its entry point is `te-synthetics`, so container arguments start with `run-tests`. It reads the mounted suite directly and needs no shell or configuration-rendering tools.

## Configure registry access

The GHCR package currently requires authentication. Use a GitHub account that can read the package and a personal access token (classic) with `read:packages`; authorize the token for organization SSO when required. Load it into `GHCR_TOKEN` from your secret manager, set the account name and namespace, then create the registry Secret used by both manifests:

```sh
export GHCR_USER='<github-user-with-package-access>'
export TE_NAMESPACE='<demo-namespace>'
(
  set +x
  set -eu
  set -o pipefail
  TE_REGISTRY_CONFIG_DIR="$(mktemp -d)"
  trap 'rm -rf "$TE_REGISTRY_CONFIG_DIR"' EXIT
  TE_REGISTRY_AUTH="$(printf '%s:%s' "$GHCR_USER" "$GHCR_TOKEN" | base64 | tr -d '\r\n')"
  printf '{"auths":{"ghcr.io":{"auth":"%s"}}}\n' "$TE_REGISTRY_AUTH" \
    > "$TE_REGISTRY_CONFIG_DIR/config.json"
  unset TE_REGISTRY_AUTH
  kubectl -n "$TE_NAMESPACE" create secret generic thousandeyes-registry \
    --from-file=.dockerconfigjson="$TE_REGISTRY_CONFIG_DIR/config.json" \
    --type=kubernetes.io/dockerconfigjson \
    --dry-run=client -o yaml | kubectl apply -f -
)
```

The temporary registry configuration contains only the GHCR credentials and is removed after Secret creation. For GitOps, deliver this image-pull Secret through your normal secret-management mechanism. If the package is made public, anonymous pulls can be used and the `imagePullSecrets` entries can be removed. See [GHCR authentication](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-to-the-container-registry) and [Kubernetes registry credentials](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/).

## Prepare the suite and token

From the repository root, load `TE_TOKEN` into your terminal environment without putting it in command history. The agents are configured directly in `thousandeyes-ci.json`. Set your account group and an existing namespace:

```sh
export TE_NAMESPACE='<demo-namespace>'
export TE_ACCOUNT_GROUP_ID='<account-group-id>'
kubectl -n "$TE_NAMESPACE" create configmap thousandeyes-suite \
  --from-file=thousandeyes-ci.json=thousandeyes-ci.json \
  --from-literal=account-group-id="$TE_ACCOUNT_GROUP_ID" \
  --dry-run=client -o yaml | kubectl apply -f -

set +x
printf 'TE_TOKEN=%s\n' "$TE_TOKEN" | \
  kubectl -n "$TE_NAMESPACE" create secret generic thousandeyes-api \
  --from-env-file=/dev/stdin --dry-run=client -o yaml | kubectl apply -f -
```

The ConfigMap contains the suite and an `account-group-id` key. Each Job reads the account group from that key and passes it through the CLI's `--account-group-id` override. The Secret has a `TE_TOKEN` key, which both Job examples reference. Keep shell tracing disabled when handling the token. For a GitOps deployment, deliver the ConfigMap and Secret through your normal configuration and secret-management mechanism; do not commit the generated Secret YAML.

All three resources must exist in the namespace where the Job runs. The Jobs read the suite from `/config/thousandeyes-ci.json`, send the token through the environment, print sanitized JSON to their logs, and use the runner exit code for success or failure. They use a five-minute runner timeout, a six-minute Job deadline, and no retries.

For candidate validation, edit the suite to target the candidate or preview endpoint explicitly. A weighted endpoint may measure the stable revision. Selected ThousandEyes agents must be able to reach that endpoint; a Job running inside Kubernetes does not change their network reachability.
