# Hi, I'm Souvik Biswas 👋

Backend and DevOps engineer. I build Go and Node.js services, ship them with Docker, Kubernetes and AWS, and contribute to cloud-native open source.

📫 souvikbiswas.dev@gmail.com · 🌐 [Portfolio](https://souvikbiswas-portfolio.pages.dev) · 💼 [LinkedIn](https://linkedin.com/in/souvik-biswas-dev)

## Open source (merged PRs)

| Project | Change | PR |
|---|---|---|
| Podman | Fixed a pod-lock hang: `--sdnotify=healthy` held the pod lock during the health wait, blocking `pod inspect` and `create --pod`; released the lock before the wait and added a BATS regression test | [podman#30112](https://github.com/podman-container-tools/podman/pull/30112) |
| Longhorn (CNCF) | Fixed RWX workload pods staying on a dead NFS mount after a share-manager failover: the remount check used a strict `After` on one-second timestamps, so a replacement pod starting in the same second was skipped and never retried; now skips only when it started strictly before the request, with a same-second regression test | [longhorn-manager#5447](https://github.com/longhorn/longhorn-manager/pull/5447) |
| Open Cluster Management (CNCF) | Fixed a cache race in the work agent store: deleting an old `ManifestWork` could also remove a same-name replacement with a new UID, so the agent treated it as missing until a restart; `Delete` is now UID-aware, delete and receive share a mutex, and a regression test fails without the fix | [sdk-go#241](https://github.com/open-cluster-management-io/sdk-go/pull/241) |
| Cortex (CNCF) | Fixed the compactor downloading parquet-converter files it never reads. The download code is vendored Thanos, so the compactor's per-tenant bucket now hides `*.parquet` and the converter markers from listings, while the blocks cleaner still sees them; added a compaction-cycle test that fails without the fix | [cortex#7972](https://github.com/cortexproject/cortex/pull/7972) |
| Grafana | Fixed `MultiCombobox` stealing focus under React StrictMode, and Delete/Backspace on a chip clearing every selected item; both came from one wrong default `initialActiveIndex` | [grafana#136939](https://github.com/grafana/grafana/pull/136939) |
| Backstage (CNCF) | Migrated the `bookmarks` plugin from Material UI to Backstage UI (React/TypeScript): removed all `@mui/*` dependencies and updated the Jest and Playwright e2e tests, keeping the workspace's 100% coverage gate | [community-plugins#12058](https://github.com/backstage/community-plugins/pull/12058) |
| Flux (CNCF graduated) | `flux get` / `flux reconcile` accept kubectl-style `TYPE/NAME` args, e.g. `hr/podinfo`. Also found, filed and fixed five bugs, each with a test that fails without the fix and a backport to v2.10.x: `flux version` misparsing digest-only controller images; `GetLatestVersion` returning an empty version with no error on non-200 responses such as a rate limit; `flux create tenant` accepting namespace and service account names Kubernetes rejects; `flux plugin install` writing through a symlinked plugin binary and truncating its target (installs are now written to a temp file and renamed); and `flux bootstrap` printing `%!w(...)` instead of the error in a clean-directory warning | [flux2#6134](https://github.com/fluxcd/flux2/pull/6134), [#6228](https://github.com/fluxcd/flux2/pull/6228), [#6230](https://github.com/fluxcd/flux2/pull/6230), [#6240](https://github.com/fluxcd/flux2/pull/6240), [#6243](https://github.com/fluxcd/flux2/pull/6243), [#6245](https://github.com/fluxcd/flux2/pull/6245) |
| kcp | Added e2e tests proving authz webhook grants can't bypass the required-groups and system-CRD gates, and that a webhook Deny overrides RBAC | [kcp#4517](https://github.com/kcp-dev/kcp/pull/4517) |
| OpenTelemetry Collector (CNCF) | `mdatagen` now generates README docs for `exported_configs`: scalar types, shared `$ref` types and escaped table cells | [opentelemetry-collector#16168](https://github.com/open-telemetry/opentelemetry-collector/pull/16168) |
| Open Cluster Management (CNCF) | Diagnosed a ~1% e2e flake in the klusterlet operator (double agent rollout plus a 163s leader-election wait against a 150s test timeout); merged a test-only fix | [ocm#1756](https://github.com/open-cluster-management-io/ocm/pull/1756) |

[All merged PRs →](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Asouvik-biswas-dev+-user%3Asouvik-biswas-dev)

## Projects

- **[BackupVouch](https://github.com/souvik-biswas-dev/backupvouch)**: Kubernetes operator in Go (kubebuilder) that restores each PostgreSQL backup into a throwaway database and runs SQL checks, so a backup only counts once it is proven to restore. Cosign-signed images, GitHub Actions CI.
- **[Respawn](https://github.com/souvik-biswas-dev/respawn)**: small-team platform defined entirely as code (Terraform, Ansible, k3s, ArgoCD, SOPS) with scripted failure drills that time recovery and count lost rows.
- **[DriftWatch](https://github.com/souvik-biswas-dev/DriftWatch)**: Go service that compares running Docker containers with the docker-compose.yml in GitHub and flags 5 kinds of drift within 60 seconds. Agent pushes state over HTTPS, so servers never accept inbound connections.
- **[ReviewFlow](https://github.com/souvik-biswas-dev/ReviewFlow)**: real-time code review in Go with a race-free WebSocket room manager and a gqlgen GraphQL layer, no message broker.
- **School Portal 360** ([live](https://schoolportal360.com)): multi-tenant school ERP in production for 1,000+ students (Next.js, MongoDB, Redis, Docker, Kubernetes).

## Stack

- **Languages:** Go, TypeScript, JavaScript, C++
- **Backend:** Gin, Node.js, Express, GraphQL, WebSockets, BullMQ
- **Data:** PostgreSQL, MongoDB, Redis
- **Infra:** AWS, Docker, Kubernetes, Nginx, Caddy, GitHub Actions
