# GitOps install (ArgoCD)

The GitOps path deploys the **same product** as the [helm install](/operate/install), but ArgoCD
continuously reconciles it from a **per-environment Git repo**, secrets come from **Vault → External
Secrets Operator** (never in git), and the product runs the **released OCI chart** pinned to a version.
Identity is **declarative and reproducible** — a rebuilt cluster comes back with the same admin + SSO.

::: tip When to use this
Choose GitOps when you want continuous drift-correction, an audit trail of every change, and credentials
that never touch git. For a straightforward one-shot install, the [helm path](/operate/install) is simpler.
Both are production paths and share the same identity model.
:::

## What you'll create

- **A per-environment GitOps repo** — the desired state for this cluster: the app-of-apps, the OCI-chart
  pin, vendored CRDs, and per-environment values. You scaffold it with the `customer:init` generator.
- **A bootstrap** — the one imperative step that stands up ArgoCD + Vault + a few operators, seeds Vault
  from your secrets, and points ArgoCD at your repo. ArgoCD deploys everything else.

## Prerequisites

- A conformant Kubernetes cluster (see [Requirements](/operate/requirements)) with a default StorageClass
  and DNS for `*.your-domain`.
- The product tooling checked out (the `Taskfile` + `bootstrap/` machinery that performs the bootstrap).
- A Git host for your environment repo + a **read-only deploy key** ArgoCD can use (or use the bundled
  in-cluster Git mirror for an air-gapped / no-external-repo install).

## 1. Scaffold your environment repo

```bash
CUSTOMER=acme DOMAIN=gw.acme.com \
  REPO_URL=git@github.com:acme/aigw-gitops.git \
  TLS_MODE=letsencrypt TUNNEL=false \
  task customer:init
```

This writes a ready-to-commit repo under `./gitops-acme/`:

- `config.yaml` — the one file that defines this environment (domain, repo URL, TLS mode, namespace prefix).
- `version.yaml` — the released component matrix + the **OCI product-chart pin**.
- `platform/` + `platform-config/` — the ArgoCD app-of-apps + ESO/namespaces.
- `platform-values/` — foundation config re-rendered for **your** domain.
- vendored `manifests/crds/gateway-api` + `vendor/charts/mimir-standalone` (the non-OCI deps).
- `secrets.example.yaml` + a `README`.

Commit and push it, then add the deploy key to ArgoCD's repo credentials.

## 2. Fill in secrets

Copy `secrets.example.yaml` to a **git-ignored** `secrets.yaml` and fill it — provider keys, OIDC client
secret, database passwords, and the identity values:

```yaml
gateway:
  platformAdminPassword: "<initial break-glass admin password>"
  bootstrapIdpClientSecret: "<your SSO OAuth client secret>"
  # …the rest of the REPLACE_ME values…
```

These are seeded into **Vault** at bootstrap; ESO then materializes them as Kubernetes Secrets. They never
enter git.

## 3. Turn on the platform admin + SSO

In your environment's product-chart overlay (`platform-values/gitops-overrides-prod.yaml` in the generated
repo — `customer:init` seeds it with these blocks), enable the declarative identity:

```yaml
keycloak:
  platformAdmin:
    enabled: true
    username: admin@acme.example    # created once into the admin group; console-authoritative after
  bootstrapIdp:
    enabled: true
    providerId: google              # google | oidc
    clientId: "<your-oauth-client-id>"
    hostedDomain: acme.example       # optional Google workspace gate
```

## 4. Bootstrap

One command stands up ArgoCD + Vault + External Secrets + the operators, seeds Vault from your secrets file,
adds the read-only deploy key as ArgoCD's repo credentials, and applies the root app-of-apps pointed at your
repo. ArgoCD reconciles everything else. Override the coordinates via env vars:

```bash
GHCR_USER=<user> GHCR_TOKEN=<token> \
  GKCTX_PROD=<your-kube-context> GCLUSTER_PROD=<cluster-name> \
  PROD_REPO_URL=git@github.com:acme/aigw-gitops.git \
  PROD_DEPLOY_KEY=~/.ssh/acme-aigw \
  GITOPS_SECRETS=secrets.yaml \
  NS_PREFIX=acme- REGISTRY=ghcr.io \
  task gitops:bootstrap:prod
```

::: warning The reference bootstrap provisions k3d
`gitops:bootstrap:prod` is Opsta's own single-node reference — it **creates a local k3d cluster** for
`GCLUSTER_PROD` if one doesn't already exist. On **your** conformant cluster (RKE2, EKS, GKE, …), point
`GKCTX_PROD` at it and run the same foundation steps — redis-operator, **Vault** (seeded), **ArgoCD** +
repo-creds, and the **root app-of-apps** — skipping the k3d-provisioning line. A fully cluster-agnostic
one-command bootstrap is on the roadmap; until then treat this task as the tested reference to adapt.
:::

ArgoCD then reconciles the whole stack. Watch it converge:

```bash
kubectl -n argocd get applications -w
```

## 5. Verify and sign in

When every Application is `Synced / Healthy`, point wildcard DNS at the gateway and open
`https://console.your-domain`:

- **Sign in with SSO** (if you enabled `bootstrapIdp`), or
- **the platform admin** — `keycloak.platformAdmin.username` with the initial password you set.

Add/remove admins and identity providers in the console afterward — those changes persist across upgrades.

::: warning Realm changes need one extra sync
Enabling `platformAdmin`/`bootstrapIdp` (or any realm change) updates a ConfigMap the identity importer
reads. Because the importer runs *before* the product app updates that ConfigMap in a combined sync, trigger
**re-run the identity import** after the deploy settles so the change is applied — then verify the admin
exists and can sign in. Use the task (it patches the `keycloak` Application to re-run config-cli against the
current realm ConfigMap):

```bash
KCTX=<your-kube-context> task gitops:apply-realm
```
:::

## Air-gapped

The bundled **in-cluster Git mirror** removes the need for an external Git host, and the product chart +
images can be mirrored into your own registry. See [Air-gapped install](/operate/air-gap).

## Next steps

- [High availability](/operate/high-availability) — multi-replica production mode.
- [Backup & DR](/operate/backup-and-dr) — the self-hosted backup stack.
- [Configuration](/operate/configuration) — the full config surface.
