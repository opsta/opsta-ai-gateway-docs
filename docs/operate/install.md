# Install

The whole platform is **one Helm chart** with **one values file**. You set a base domain, choose a TLS mode,
pick a few high-level toggles, and install. The chart brings up the gateway, control plane, database, identity,
observability, and console together.

::: info Prerequisite
Make sure your cluster meets the [Requirements](/operate/requirements) first — Kubernetes ≥ 1.28, a default
StorageClass, a base domain, and a way to issue a wildcard certificate.
:::

## Install modes

The platform supports **two install modes** — both deploy the *same* Helm chart; they differ only in *how*
releases are applied and reconciled, not in what runs:

- **Helmfile (default, recommended).** The tested production path documented on this page: one chart, one
  values file, `helmfile sync`. This is what [Requirements](/operate/requirements),
  [Production deployment (HA)](/operate/deploy/ha), and the deployment runbook target.
- **ArgoCD GitOps (production).** A continuously-reconciled, drift-correcting, audited deploy via an ArgoCD
  **app-of-apps**, with secrets sourced from **Vault → External Secrets Operator** (kept out of git
  entirely) and the **released OCI chart** pinned per environment. Each environment gets its own GitOps
  repo — scaffold one with the **`customer:init` generator** (it writes the app-of-apps, the OCI-chart
  pin, vendored CRDs, and per-environment values). See the **[GitOps install walkthrough](/operate/deploy/gitops)**.
  Identity is **declarative and reproducible** (see
  below): a rebuilt cluster comes back with the same admin + SSO, no out-of-band step. HA Vault and
  CI-driven multi-cluster promotion continue to harden on the roadmap; the single-cluster production path
  is what runs Opsta's own gateway.

::: tip Which to use
Both are production paths. Use **helmfile** for a straightforward `helm/helmfile sync` install; use **GitOps**
when you want continuous drift-correction, an audit trail, and secrets that never touch git. They deploy the
same chart and share the same declarative identity model.
:::

## Deployment topology

```mermaid
flowchart TB
  subgraph edge["Edge"]
    DNS["Wildcard DNS · *.your-domain"]
  end
  subgraph cluster["Your Kubernetes cluster"]
    direction TB
    GW["Gateway · data plane"]
    CON["Web console"]
    CP["Control plane · API"]
    DB[("PostgreSQL")]
    KC["Keycloak · identity"]
    RD[("Redis")]
    OBS["Observability · LGTM"]
    CON --> CP
    CP --> DB
    CP -. reconcile .-> GW
    GW --> RD
    GW --> OBS
    CON --> KC
  end
  DNS --> GW
  DNS --> CON
  DNS --> KC
  DNS --> OBS
```

## 1. Add the chart repository

The chart is published as an OCI artifact at `oci://ghcr.io/opsta/opsta-ai-gateway/charts/opsta-ai-gateway`.
The chart **and all product images are public** — no registry login is required to pull them. (For an
air-gapped install you mirror them into your own registry instead; see [Air-gapped install](/operate/air-gap).)

```bash
helm registry login ghcr.io   # only if you mirrored the chart into a private registry
```

## 2. Write your values file

Create a `values.yaml` that captures the decisions for this environment. The minimum is your domain, a TLS mode,
identity, and a bootstrap admin:

```yaml
global:
  baseDomain: ai-gateway.example.com
  subdomainSeparator: "."        # "." for two-level names, "-" for single-level under a parent wildcard
  highAvailability: false        # true for production multi-replica

tls:
  mode: letsencrypt              # letsencrypt | provided | selfsigned
  letsencrypt:
    email: platform@example.com
    dns01:
      provider: cloudflare
      dnsZone: example.com

# Identity — declarative and create-once, then console-authoritative (v1.26.0). The initial admin and
# SSO are seeded from config on the first deploy; afterward you manage them in the console and re-deploys
# never clobber your changes. A rebuilt cluster comes back with the same identity — no out-of-band script.
keycloak:
  platformAdmin:
    enabled: true
    username: admin@example.com    # the first person who can sign in. Created once into the admin group;
                                    # change the password in-console later — re-deploys never reset it.
  bootstrapIdp:                     # optional SSO. You can also add/change providers in-console; those persist.
    enabled: true
    providerId: google             # google | oidc
    clientId: "<your-oauth-client-id>"
    hostedDomain: example.com       # optional: restrict Google logins to your workspace domain

controlPlane:
  enabled: true
postgres:
  enabled: true                  # control plane needs its database
```

The initial admin password and the SSO client secret are **secrets** — put them in your separate secrets file
(`keycloak.platformAdminPassword`, `keycloak.bootstrapIdpClientSecret`), never in `values.yaml`. If you use
`tls.mode: letsencrypt` with the **cloudflare** DNS-01 solver above, that same secrets file must also hold your
Cloudflare API token (`cloudflareApiToken`, scoped to `Zone:DNS:Edit` for the domain) — cert-manager uses it to
solve the ACME challenge for your wildcard certificate.

Secrets (provider keys, OIDC client secret, database passwords) live in a **separate, git-ignored** values file
or in pre-existing Kubernetes Secrets — never in the file you commit. See
[Configuration](/operate/configuration#secrets) and [Hardening](/security/hardening).

::: warning Keep secrets out of git
Set `secrets.createFromValues: true` and supply a local secrets file, **or** set it to `false` and reference
existing Secrets managed by Vault/sealed-secrets. Do not put credentials in your main `values.yaml`.
:::

## 3. Install

Alongside the product chart the platform needs three operators — **cert-manager**, a **Redis operator**, and
**CloudNativePG** — plus the **Gateway API CRDs**. The **product chart itself does not install the operators**;
it renders the resources they reconcile (Issuer/Certificate, Redis, a PostgreSQL cluster). So install one of two ways.

### Recommended — helmfile (operators + platform together)

The tested path brings up the operators (gated by the `certManager.enabled` / `redisOperator.enabled` /
`cnpg.enabled` toggles) and the Gateway API CRDs, then the product chart, in the right order — all from your one
values file:

```bash
helmfile sync   # run with your values file; the tested end-to-end install
```

### Alternative — `helm install` (bring your own operators)

If the three operators **and** the Gateway API CRDs are already on the cluster (see
[Reuse existing operators](/operate/byo-operators) and [Requirements](/operate/requirements)), install just the
product chart:

```bash
helm install opsta-ai-gateway oci://ghcr.io/opsta/opsta-ai-gateway/charts/opsta-ai-gateway \
  --version 1.27.0 \
  --namespace opsta-ai-gateway --create-namespace \
  -f values.yaml -f secrets-values.yaml
```

::: warning The product chart does NOT install the operators
Installing *only* the product chart on a bare cluster leaves its Issuer/Certificate/Redis/PostgreSQL resources
with no controllers to reconcile them — no TLS and no database. Use helmfile, or install the three operators +
the Gateway API CRDs first.
:::

## 4. Wait for readiness

The control plane runs database migrations and a first reconcile before it reports ready — this guarantees the
gateway is never half-configured.

```bash
kubectl -n opsta-ai-gateway rollout status deploy/control-plane
kubectl -n opsta-ai-gateway get pods
```

```bash
$ kubectl -n opsta-ai-gateway get pods
NAME                                    READY   STATUS    RESTARTS   AGE
console-7c9b8c476f-9q4md                1/1     Running   0          12m
console-oauth2-proxy-6b746965fd-2xk8p   1/1     Running   0          12m
control-plane-5d5bf75cc8-hg82g          1/1     Running   0          12m
gateway-higress-7d8c9b6f54-p7w2n        1/1     Running   0          14m
keycloak-0                              1/1     Running   0          13m
opsta-pg-1                              1/1     Running   0          13m
redis-0                                 1/1     Running   0          13m
```

## 5. Point DNS and sign in

Create a wildcard DNS record for `*.your-domain` pointing at the gateway's ingress (or configure the Cloudflare
Tunnel). Then open `https://console.your-domain` and sign in:

- **With SSO** (if you enabled `bootstrapIdp`) — click **Sign in with Google/OIDC**.
- **As the platform admin** — `keycloak.platformAdmin.username` with the initial password you set. This is a
  break-glass account created **once**; change its password in the console afterward and re-deploys won't
  reset it. Add or remove admins and identity providers in the console — those changes persist across upgrades.

## Next steps

- [Configuration](/operate/configuration) — the full config surface, grouped by concern.
- [TLS & domains](/operate/tls-and-domains) — certificates and subdomains in detail.
- [High availability](/operate/high-availability) — turn on multi-replica production mode.
