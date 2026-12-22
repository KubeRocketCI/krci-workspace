# KubeRocketCI Components

Index of the repos in `sources/`. Each is an independent git repo. Workspace commands: `../CLAUDE.md`.

Repo details (build, layout, CRDs, rules) live in that repo's `CLAUDE.md` or `AGENTS.md` (`README.md` if it has neither). Read it before work in the repo. Do not preload other repos.

Platform: Keycloak OIDC for authentication, Kubernetes CRDs for configuration.

## Repositories

| Repo | What it is |
|---|---|
| `krci-portal` | Web UI and the platform REST/tRPC API (TypeScript). Calls the Kubernetes API with the user token. |
| `cli` | `krci` CLI (Go). Client of the portal REST API. |
| `krci-mcp-server` | MCP server (Go). Client of the portal REST API. |
| `edp-tekton` | CI: Tekton `ClusterInterceptor` (Go) and `charts/pipelines-library/`. |
| `tekton-custom-task` | `ApprovalTask` operator: manual approval gate in a PipelineRun. |
| `tekton-pipeline-queue` | `PipelineRunQueue` operator: PipelineRun concurrency. |
| `krci-cache` | HTTP cache for pipeline artifacts. |
| `edp-codebase-operator` | Core CRDs: `Codebase`, `CodebaseBranch`, `GitServer`, `CodebaseImageStream`, `CDStageDeploy`, Jira, `QuickLink`. |
| `edp-cd-pipeline-operator` | `CDPipeline` and `Stage` (environments). |
| `edp-keycloak-operator` | Configures an existing Keycloak: `Keycloak*`, `ClusterKeycloak*`. |
| `edp-nexus-operator` | Configures an existing Nexus: `Nexus*`. |
| `edp-sonar-operator` | Configures an existing SonarQube: `Sonar*`, quality gates. |
| `gitfusion` | REST adapter over GitHub, GitLab, Bitbucket, used by the portal. Reads `GitServer`. |
| `krci-audit` | Audit trail of Kubernetes mutations: capture, PostgreSQL, read API. Used by the portal. |
| `krci-env-daemon` | Wakes KEDA scale-to-zero environments on the first request. |
| `krci-security-operator` | Imports Trivy Operator reports into DefectDojo. No CRDs. |
| `edp-cluster-add-ons` | Argo CD App-of-Apps: third-party tools and their configuration. |
| `edp-install` | Umbrella Helm chart: codebase, CD pipeline and Gerrit operators, `edp-tekton`, `gitfusion`, portal. Other components install separately. |
| `krci-docs` | docs.kuberocketci.io (Docusaurus). |
| `krci-autotests` | Cross-component E2E tests (pytest, Playwright). Single-operator tests stay in the operator repo. |
| `skills` | Agent skills for platform users, over the `krci` CLI. |
| `claude-plugins` | Claude Code plugins for platform development. |
| `claude-code-telemetry` | OpenTelemetry back end for Claude Code usage. Not part of the platform. |
| `krci-agent-dispatcher` | Issue agents: GitLab issue events drive one Agent Substrate actor per issue. Includes the harness. |
| `krci-agent-images` | Issue agent images. Image contract: `krci-agent-dispatcher/docs/agent-harness.md`. |

Not in `repos.yaml`, so `bootstrap.sh` does not clone them:

| Repo | What it is |
|---|---|
| `edp-common` | Shared Go library. Users: the `edp-*` operators, `gitfusion`, the `edp-tekton` interceptor, `krci-agent-dispatcher`. |
| `edp-gerrit-operator` | Gerrit operator, optional sub-chart of `edp-install`. |
| `krci-substrate` | Helm chart for Agent Substrate, consumed through `edp-cluster-add-ons`. |

## Cross-Repo Data Flow

```
Git event
  → edp-tekton interceptor (adds Codebase/CodebaseBranch data)
  → tekton-pipeline-queue (only runs that a PipelineRunQueue selects)
  → Tekton build pipeline → image to registry, tag to CodebaseImageStream
  → edp-codebase-operator creates CDStageDeploy for auto-deploy Stages
  → Tekton deploy pipeline → Argo CD sync
```

`edp-cd-pipeline-operator` labels each `CodebaseImageStream` with the environments that consume it.

## Cross-Repo Contracts

- CRD types come from the operator repos (`api/<version>/`). Consumers: portal, interceptor, other operators.
- Portal REST API changes affect `cli` and `krci-mcp-server`.
- `krci-audit` API: `krci-audit/internal/api/oapi.yaml`; portal client: `krci-portal/packages/trpc/src/clients/krciAudit/`.
- `skills`: verify each `krci` command and flag against `cli`.

## Agent Ownership

Agents from `claude-plugins`, by layer changed.

| Work | Agent |
|---|---|
| Go: operators, `cli`, `gitfusion`, `krci-cache`, `krci-audit`, `krci-env-daemon`, `krci-security-operator`, `krci-agent-dispatcher`, `edp-tekton` interceptor, `tekton-*` | `krci-godev:go-dev` |
| `krci-agent-images`: Dockerfiles, agent profiles | `krci-devops:devops` |
| `krci-portal` | `krci-fullstack:fullstack-dev` |
| Tekton tasks, pipelines, triggers in `edp-tekton/charts/pipelines-library/` | `krci-devops:devops` |
| `krci-docs` | `krci-docs:technical-writer` |
| Release: map, branches, pins, `edp-install/RELEASES.md`, upgrade guide | `krci-release:release-train`, `krci-release:write-release-notes`, `krci-release:release-docs` |
| Cross-repo design | `krci-architect:architect` |
| Jira bug: root cause, fix, testbed verify | `/krci-triage:krci-fix-the-issue` |
