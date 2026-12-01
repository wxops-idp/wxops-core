# W'xOps Core is archived — what moves where

> [!IMPORTANT]
> **Archived on 2026-12-01.** W'xOps Core is no longer developed. Its last release is `release-2026-11-12`; PR #17 (provider-kubernetes v1.4.1, the
> platform persona's tenant pieces, the sandbox kit) was merged after it and never released. The ideas that proved themselves continue in two smaller,
> independent projects:
>
> - **[PerAuth](https://github.com/wxops-idp/PerAuth)** — *Persona Auth*: your SCM organisation decides who logs in and what they may do in Kubernetes.
> - **[DARPlane](https://github.com/wxops-idp/DARPlane)** — the application plane: a twin of a running workload for debugging, feature flags, A/B and QA
>   testing, and AI agents.
>
> A third project, **MilkyDNS** (networking between systems), starts as a proof of concept.

## Why

Core grew into fourteen packages in four API groups, written in KCL embedded into compositions, with per-package versions, an additive-only API gate and more
documentation than code (about 24,000 lines of Markdown against 4,500 of KCL). It worked — every kind reconciled on the sandbox — but it was hard to read, to
debug and to contribute to, and too broad for one maintainer. The successors split it by problem, so each can be understood, adopted and contributed to on
its own.

## Package by package

| Package | Kind | Goes to | As |
|---|---|---|---|
| `scm-connection` | `XScmConnection` | PerAuth | `XScmConnection` — **read-only**: the token only reads; the orgs and teams it finds are published in status (with a filter and a cap); an OAuth app as an add-on, its secret only by reference |
| `scm-team` | `XScmTeam` | — | not carried: teams are discovered by the connection, and a persona names its teams itself |
| `scm-repository` | `XScmRepository` | — | not carried: PerAuth writes nothing to the SCM |
| `scm-oauth-app` | `XScmOAuthApp` | PerAuth | folded into `XScmConnection` as its OAuth add-on |
| `oidc-connection` | `XOIDCConnection` | PerAuth | `XDexConnection` |
| `oidc-connector` | `XOIDCConnector` | PerAuth | `XDexConnector` — references an `XScmConnection`; Dex connectors beyond SCM (LDAP, SAML …) become possible |
| `oidc-client` | `XOIDCClient` | PerAuth | `XDexClient` — declared in GitOps by the platform team, delivering the credential to the tool's namespace (Grafana, Argo CD, OpenBao) |
| `oidc-static-password` | `XOIDCStaticPassword` | PerAuth | `XDexStaticPassword` — for break-glass and sandboxes |
| `persona` | `XPersona` | PerAuth | `XPersona` — now also holds its bindings, its member teams and the owner mapping |
| `persona-binding` | `XPersonaBinding` | PerAuth | folded into `XPersona` (`bindings`) |
| `policy` | `XPolicy` | PerAuth | `XPolicy` — each template written once in CEL, rendered as a ValidatingAdmissionPolicy or a Kyverno policy; mutation templates Kyverno-only until MutatingAdmissionPolicy is ready |
| `app` | `XApp` | DARPlane | redesigned around the twin: DARPlane references a workload the team deployed with Helm or Kustomize instead of composing it |
| `database` | `XDatabase` | — | dropped: CNPG's own `Cluster` and `Database` with External Secrets Operator do the job without a layer on top |
| `database-cluster` | `XDatabaseCluster` | — | dropped, with `database` |

## RFCs and ADRs

| Record | Where it ends | In the new projects |
|---|---|---|
| [RFC-002](rfc/002-migrate-terraform-to-opentofu.md) OpenTofu | implemented | OpenTofu stays — only for vendor APIs (PerAuth's SCM discovery) |
| [RFC-003](rfc/003-scm-connections-and-resources.md) SCM connections and resources | implemented in part | PerAuth keeps the connection, read-only; repositories, teams and OAuth-app management are not carried |
| [RFC-004](rfc/004-dex-identity-and-portal-authentication.md) Dex | implemented in part | PerAuth's `XDex*`; Portal authentication is dropped with the Portal; Dex already runs with `storage: kubernetes` |
| [RFC-005](rfc/005-git-mapped-authorization.md) Git-mapped authorization | closed | the owner label and `owner-seal` continue in PerAuth's `XPolicy` |
| [RFC-006](rfc/006-cloudflare-r2-object-storage-and-backup.md) Cloudflare R2 | **not finished** | not carried |
| [RFC-007](rfc/007-package-layout-by-api-group.md) Package layout by API group | implemented | replaced by one package and one group per project |
| [RFC-008](rfc/008-built-in-tools-identity-and-catalog.md) Built-in tools | **not finished** | one login per tool continues as PerAuth's `XDexClient`; the workspace (`XWorkspace`, `XWorkspaceClass`) and the catalog are not carried for now |
| [RFC-009](rfc/009-scm-personas.md) SCM personas | implemented (Phases 1–4) | PerAuth's core: `XPersona` with its bindings, and `XPolicy` |
| [RFC-010](rfc/010-namespaced-tenant-kinds.md) Namespaced tenant kinds | implemented | the "namespace decides the owner" contract goes to DARPlane with `XApp`; `XDatabase` is dropped |
| [ADR-001](adr/001-package-channel-label.md) Channel label | accepted | not carried — one package, one version |
| [ADR-002](adr/002-three-api-groups.md) Three API groups | accepted | superseded — one group, `wxops.cloud` |
| [ADR-003](adr/003-opentofu-workspace-engine.md) OpenTofu engine | accepted | carried |
| [ADR-004](adr/004-scm-repository-vendor-field.md) `vendor` on `XScmRepository` | accepted | not carried — no `XScmRepository` |
| [ADR-005](adr/005-kind-ownership-scope-and-naming.md) Kind ownership, scope and naming | accepted | in part — `X` plus a noun stays; the group is `wxops.cloud` for every project; the namespaced-owner rule goes to DARPlane |
| [ADR-006](adr/006-team-owner-mapping.md) Owner mapping | accepted, shipped | carried into PerAuth, declared on `XPersona` instead of a label on `XScmTeam` |

## What to bring along

**To PerAuth**

- The persona model and its reasoning: [RFC-009](rfc/009-scm-personas.md), [ADR-006](adr/006-team-owner-mapping.md), the
  [access model](core-ideas/access-model.md) (login, Pinniped's impersonation proxy, why Kyverno webhooks stay off access reviews).
- The logic, as a reference for the Go port: `kcl/persona`, `kcl/persona-binding`, `kcl/policy` (the CEL of every template), `kcl/oidc-*`. The persona port
  was proven: a Go function rendered the same status as `kcl/persona` on its three test cases.
- The rules worth keeping as tests: only `XPersona` may emit RBAC, and only bindings, never roles; a persona never holds a `system:` group or user; personas
  reach a role only through aggregation labels (`providers/rbac/aggregate-persona.yaml`).
- The sandbox kit ([`examples/sandbox/`](../examples/sandbox/README.md)) as the first end-to-end test suite: its rows say exactly who may do what.
- The bootstrap steps for OpenBao, External Secrets Operator, Dex and Pinniped from [setup](../docs/user-guide/setup.md).

**To DARPlane**

- The twin design: [Darlane](core-ideas/darlane.md) — the `XDarlane` claim with a mandatory `ttl`, built as a composition function, never a controller.
- `kcl/app` as a reference for what an application needs (probes, volumes, secrets, the Darlane block), and RFC-010's tenant contract and `env-gate` rows.
- The agent safety notes in the [access model](core-ideas/access-model.md#data-boundary-and-audit) and [Darlane](core-ideas/darlane.md#agents).

**To MilkyDNS** — as input for its proof of concept, not as a design: [multi-cluster](core-ideas/multi-cluster.md) (naming, gateways, and its nine open
decisions).

**Left behind:** the database packages, RFC-006, the workspace and catalog of RFC-008, the Portal docs, the per-package release machinery and the golden
snapshots.

## If you run W'xOps Core today

Clusters keep working on `release-2026-11-12`; there will be no further fixes. **Never remove a Configuration to clean up while its XRs are still in use**:
deleting a Configuration deletes its XRDs, and deleting an XRD deletes every XR of that kind — and, for kinds whose composed objects delete their resources,
the resources behind them.
