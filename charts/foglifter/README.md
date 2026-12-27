# FogLifter® Helm Chart

## Prerequisites

- Kubernetes cluster (version 1.30+)
  - The cluster must have a default storage class configured for dynamic
    persistent volume provisioning
  - The cluster should optionally be configured to provision load balancers
    for LoadBalancer type services to enable external access to the FogLifter® UI
- Helm 3.0+
- Access to a container registry for FogLifter® images (credentials required)
  - This will typically be shared as a file named `foglifter-pullsecret.yaml`
- `kubectl` configured to access the target cluster

## Installation Guide

### Step 1: Add the FogLifter® Helm Repository

Add the FogLifter® Helm chart repository:

```bash
helm repo add foglifter https://vso-inc.github.io/foglifter-helm
helm repo update
```

### Step 2: Install the required Kubernetes secrets

Create the `foglifter` namespace:

```bash
kubectl create namespace foglifter
```

Apply the FogLifter® image-pull secret:

```bash
kubectl apply -f foglifter-pullsecret.yaml
```

Generate required authentication secrets:

```bash
helm template foglifter foglifter/foglifter \
  --namespace foglifter \
  --set apiSecret.create=true \
  --set createMongoSecret=true \
  --set createPostgresRoleSecrets=true \
  --show-only templates/apisecret.yaml \
  --show-only templates/mongosecret.yaml \
  --show-only templates/postgres-role-secrets.yaml \
  | kubectl apply -f -
```

### Step 3: Install FogLifter®

Install the FogLifter® Helm chart:

```bash
helm upgrade --install foglifter foglifter/foglifter \
  --namespace foglifter
```

(Optional) To customize the installation, download and modify the values file:

```bash
helm show values foglifter/foglifter > values.yaml
# Edit values.yaml as needed
helm upgrade --install foglifter foglifter/foglifter \
  --namespace foglifter \
  --create-namespace \
  --values values.yaml
```

### (Optional) Add-on services

Several services ship disabled (`enabled: false`) and are enabled per install,
e.g. `--set nlqServer.enabled=true`:

- `compliance` — the compliance API (with an optional bundled MSSQL instance via
  `mssql.enabled=true`).
- `nlqServer`, `nlqAgent`, `assistant`, `foghorn` (PostgREST).

- **Compliance.** Backed by MSSQL; provide connection details via the
  `compliance.secret` block (or an existing secret) and, if using the bundled
  database, set `mssql.enabled=true`. A pre-install Job initializes the schema.
- **Postgres.** `nlqAgent`, `assistant`, and `foghorn` use the built-in
  CloudNativePG cluster. Their roles and databases are provisioned from the
  default `cluster` block; their role password secrets are minted by the Step 2
  render (`createPostgresRoleSecrets=true`). `nlqServer` also connects to the
  `foghorn` database as the read-only `foghorn_readonly` role (see below).
- **NLQ server.** Serves the FogHorn Insights MCP endpoint
  (`/api/ai/nlq/context/mcp`), which `nlqAgent` calls, and `/health`. It
  queries FogHorn with the read-only credential in `foghorn.postgres` (secret
  `foglifter-pg-foghorn-readonly`), never the `foghorn_etl` one, and does not
  start without it: `nlqServer.enabled` requires `foghorn.enabled` and
  `cluster.enabled`, and the render fails otherwise. (`nlqServer.foghornQuery`
  is gone; a values file that still sets it is ignored.)
- **Agent provider keys.** `nlqAgent` and `assistant` read AI-provider keys
  from an out-of-band Secret named by `agentSecretName` (default
  `foglifter-agent-secret`): `AZURE_API_KEY` and `AZURE_RESOURCE_NAME` for
  `MODEL_PROVIDER=azure` (both required, or the agents fail their boot), or
  `OPENAI_API_KEY` for `openai`. Create it separately — it is never rendered
  by this chart.
- **FogHorn.** Requires the CNPG cluster (`cluster.enabled=true`). A
  post-install/upgrade Job applies the schema grants the CNPG CRs cannot express.
- **Routing.** The agent and FogHorn routes strip their path prefix via the
  Gateway API `URLRewrite` filter, which requires a Gateway controller that
  implements it (Traefik v3.1+).

### Step 4: Verify Installation

Check the deployment status:

```bash
kubectl get pods -n foglifter
kubectl get services -n foglifter
```

(Optional) the deployment status can be monitored with `watch`:

```bash
watch kubectl get pods -n foglifter
```

Wait for all pods to reach `Running` state.

### Step 5: Set the admin password

On a new install, api-service creates the `admin` account with a random password
that is not shown. Set your own before the first sign-in; you are prompted for it:

```bash
kubectl exec -it -n foglifter deploy/foglifter-apiservice -- \
  node core/dist/apps/foglifter-api-service/cli.js set-password --username admin
```

The password needs at least 8 characters, with an uppercase letter, a lowercase
letter, a digit and one of `@$!%*#?&`, and no other characters.

To choose the password in advance instead, add an `ADMIN_PASSWORD` key to the API
secret (`foglifter-api-secret`) before the first start. If it does not meet the
rules above, api-service does not start. It is read only when the account is
created: changing it later has no effect, so use `set-password` for that.

This applies to FogLifter® releases after 5.2.0. On an install created by an
earlier release, the admin password does not change on upgrade. If it is still
the old default, change it with `set-password`.

## Accessing FogLifter®

Retrieve the service endpoint:

```bash
kubectl get svc -n foglifter foglifter-traefik
```

If the cluster is configured to provision load balancers for LoadBalancer type
services, the external IP/DNS will be shown in the output.

Navigate to this address in a web browser to access the FogLifter® UI.

## Troubleshooting

View logs for a specific pod:

```bash
kubectl get pods -n foglifter
kubectl logs <pod-name> -n foglifter
```

Check Helm release status:

```bash
helm status foglifter -n foglifter
```

## Uninstalling

To uninstall FogLifter®:

```bash
helm uninstall foglifter -n foglifter
```
