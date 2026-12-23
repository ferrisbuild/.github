<p align="center">
  <img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/ferrisbuild-logo.svg" alt="FerrisBuild logo" width="96" height="96" />
</p>

<h1 align="center">FerrisBuild</h1>

<p align="center">
  <strong>Self-hostable Bazel Remote Execution, Cache, BES, and CRIU-warm CI jobs, written in Rust.</strong><br/>
  Zero database to run. Built for Bazel teams that want fast, observable builds on their own infrastructure.
</p>

<p align="center">
  <a href="https://github.com/ferrisbuild/ferrisbuild/releases"><img src="https://img.shields.io/github/v/release/ferrisbuild/ferrisbuild?color=F54A00&label=release" alt="Latest release" /></a>
  <a href="https://github.com/ferrisbuild/ferrisbuild/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ferrisbuild/ferrisbuild?color=F54A00" alt="MIT License" /></a>
  <a href="https://github.com/orgs/ferrisbuild/packages"><img src="https://img.shields.io/badge/GHCR-linux%2Famd64%20%7C%20arm64-F54A00" alt="Multi-arch GHCR images" /></a>
  <a href="https://github.com/apps/ferrisbuild"><img src="https://img.shields.io/badge/GitHub%20App-FerrisBuild-18181B?logo=github" alt="FerrisBuild GitHub App" /></a>
  <a href="https://app.ferris.build"><img src="https://img.shields.io/badge/UI-app.ferris.build-F54A00" alt="FerrisBuild UI" /></a>
</p>

---

### Why FerrisBuild?

As Bazel moves its own core to Rust ([Project Skymetal](https://github.com/bazelbuild/bazel/issues/32824)), **FerrisBuild** brings the same zero-GC, single-binary Rust architecture to Remote Execution, Cache, BES, and CRIU-warm CI.

Most Bazel RBE stacks force a trade-off between heavyweight clusters with external databases and opaque proprietary SaaS. FerrisBuild gives you the full remote build stack in one open-source Rust codebase:

- **Warm CI jobs with CRIU (`ferris-runner`):** Stop paying Bazel cold-analysis tax on every ephemeral CI pod. A producer keeps an analyzed Bazel server per CI job, checkpoints it with CRIU, and every job pod restores a warm server in seconds instead of analyzing from scratch.
- **Zero database, pure Rust (`ferris-server`):** Run two replicas backed by local disk and S3, with no PostgreSQL, Redis, or external coordinator to babysit. One server handles **REAPI v2** (CAS, Action Cache, ByteStream, Execution, Capabilities), **Remote Asset** pull-through download caching, **Build Event Service (BES)**, the **Web UI**, and warm-job planning.
- **Autoscaling sandboxed workers (`ferris-worker`):** Workers dial outbound to the server and run actions inside `bubblewrap` sandboxes. Scale worker pools up or down dynamically with zero static registration.
- **GitHub Actions & AI-ready observability:** Inspect invocations, timelines, logs, and cache misses in the Web UI, get one-click PR commit status links via the [FerrisBuild GitHub App](https://github.com/apps/ferrisbuild), and let coding agents query build results directly through the built-in **MCP server**.
- **Built strictly for Bazel:** Every protocol detail, credential helper (`ferris-cli` + OIDC), and conformance suite is designed and tested end-to-end against Bazel.

---

### Architecture at a Glance

| Component | Where it runs | What it does |
| :--- | :--- | :--- |
| **Server** | Cluster (2 replicas, disk + S3) | REAPI v2 cache & execution, Remote Asset proxy, BES Web UI, MCP server, and warm-job planner. No database. |
| **Worker** | Autoscaling nodes (`amd64`/`arm64`) | Connects outbound to the server and runs Bazel actions in `bubblewrap` sandboxes. |
| **Runner** | Ephemeral CI pods | Checkpoints analyzed Bazel servers with CRIU and restores them warm on every CI job. |
| **CLI** | Developer laptops (`macOS`/`Linux`) | OIDC login, Bazel credential helper, and local MCP bridge for AI coding agents. |

<sub>Binaries: <code>ferris-server</code>, <code>ferris-worker</code>, <code>ferris-runner</code>, <code>ferris-cli</code></sub>

```mermaid
flowchart LR
    Dev["Laptop (CLI) / CI (Runner + CRIU)"] -->|REAPI v2 + BES| Server["Server (Rust, Disk + S3, No DB)"]
    Server <-->|Outbound + Bubblewrap| Workers["Autoscaling Workers"]
    Server --> UI["Web UI + GitHub Statuses + MCP"]
```

---

### Get Started

- **Try on your laptop:** Run a server and worker locally with [`local/README.md`](https://github.com/ferrisbuild/ferrisbuild/blob/main/local/README.md)
- **Deploy to Kubernetes (EKS):** Self-host with the official [Helm chart](https://github.com/ferrisbuild/ferrisbuild/blob/main/chart/README.md) and [install guide](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/install.md)
- **Connect CI & PR statuses:** Wire up [GitHub Actions / OIDC](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/github.md) or [ephemeral runners](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/ephemeral-runners.md), and install the [FerrisBuild GitHub App](https://github.com/apps/ferrisbuild)
- **Query builds from AI agents:** Connect your coding assistant to the [built-in MCP server](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/mcp.md)
- **Read the architecture:** Start with [`docs/architecture.md`](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/architecture.md)

---

### Repositories

| Repository | Description |
| :--- | :--- |
| [**ferrisbuild/ferrisbuild**](https://github.com/ferrisbuild/ferrisbuild) | Core Rust RBE server, worker, CRIU warm-job runner, CLI, BES Web UI, MCP server, and Helm chart (**MIT**) |
| [**Container Images (GHCR)**](https://github.com/orgs/ferrisbuild/packages) | Public multi-arch `ferris-server` and `ferris-worker` images (`linux/amd64`, `linux/arm64`) |
