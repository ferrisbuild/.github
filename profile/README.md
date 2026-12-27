<p align="center">
  <img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/ferrisbuild-logo.svg" alt="FerrisBuild logo" width="96" height="96" />
</p>

<h1 align="center">FerrisBuild</h1>

<p align="center">
  <strong>Self-hostable Bazel Remote Execution, Cache, BES, and CRIU-warm CI jobs, written in Rust.</strong><br/>
  Zero database to run. Built for Bazel teams that want fast, observable builds on their own infrastructure.
</p>

<p align="center">
  <a href="https://github.com/ferrisbuild/ferrisbuild/releases"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/badges/release.svg" alt="Latest release v4.5.1" /></a>
  <a href="https://github.com/ferrisbuild/ferrisbuild/blob/main/LICENSE"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/badges/license.svg" alt="MIT License" /></a>
  <a href="https://github.com/orgs/ferrisbuild/packages"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/badges/ghcr.svg" alt="Multi-arch GHCR images" /></a>
  <a href="https://github.com/apps/ferrisbuild"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/badges/github-app.svg" alt="FerrisBuild GitHub App" /></a>
  <a href="https://app.ferris.build"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/badges/ui.svg" alt="FerrisBuild UI" /></a>
  <a href="https://www.youtube.com/@ferrisbuild"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/badges/youtube.svg" alt="FerrisBuild YouTube Courses" /></a>
</p>

---

### Try It in 30 Seconds (Homebrew)

Install the single-binary local server, BES Web UI, and execution worker on macOS (`arm64`) or Linux (`arm64`, `amd64`):

```bash
brew install ferrisbuild/tap/ferris
ferris start --worker
ferris env --write
bazel build --config=ferris-rbe //...
ferris ui
```

> Prefer cache + BES only as a background service? Run `brew services start ferris` and build with `bazel build --config=ferris //...`. See [`docs/local.md`](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/local.md) and [`homebrew-tap`](https://github.com/ferrisbuild/homebrew-tap).

### Use in GitHub Actions (OIDC, Zero Secrets)

Add `try-import %workspace%/.bazelrc.ferris` to your `.bazelrc`, then enable BES, remote cache, or remote execution with short-lived GitHub OIDC tokens:

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: actions/checkout@v4
  - uses: ferrisbuild/ferrisbuild/github/setup@v4.5.1
    with:
      tenant: gh-your-repo
      version: v4.5.1
      sha256: <archive-sha256>
      remote-cache: true
  - run: bazel test //...
```

Full setup options (`remote-execution`, `remote-downloader`, `graph`, and CRIU warm ARC runners via `github/prepare`) are in [`docs/github.md`](https://github.com/ferrisbuild/ferrisbuild/blob/main/docs/github.md).

---

### Design Principles

FerrisBuild is an MIT-licensed Rust implementation of Bazel's Remote Execution API v2, Remote Asset, Build Event Service, and CRIU-warm CI runners, designed to be easy to try locally and straightforward to self-host:

- **Warm CI jobs with CRIU (`ferris-runner`):** Avoid repeating cold Bazel analysis on every ephemeral CI pod. A producer keeps an analyzed Bazel server per CI job, checkpoints it with CRIU, and each job pod restores a warm server in seconds.
- **No external database (`ferris-server`):** Run two replicas backed by local disk and S3, with no external database or coordinator to operate. One server handles **REAPI v2** (CAS, Action Cache, ByteStream, Execution, Capabilities), **Remote Asset** pull-through download caching, **Build Event Service (BES)**, the **Web UI**, and warm-job planning.
- **Autoscaling sandboxed workers (`ferris-worker`):** Workers dial outbound to the server and run actions inside `bubblewrap` sandboxes. Scale worker pools up or down dynamically with zero static registration.
- **GitHub Actions & AI-ready observability:** Inspect invocations, timelines, logs, and cache misses in the Web UI, get one-click PR commit status links via the [FerrisBuild GitHub App](https://github.com/apps/ferrisbuild), and let coding agents query build results directly through the built-in **MCP server**.
- **Twelve-Factor App architecture:** Environment-first configuration (`CLI flag > env var > default`), disposable spot-safe processes with fast startup and graceful shutdown (`/healthz`, `/readyz`, Kubernetes `Lease` failover), structured logs and `/metrics`, and dev/prod parity between the local `ferris` binary and cluster deployments.
- **Built strictly for Bazel:** Every protocol detail, credential helper (`ferris-cli` + OIDC), and conformance suite is designed and tested end-to-end against Bazel.

---

### Architecture at a Glance

| Component | Where it runs | What it does |
| :--- | :--- | :--- |
| **Local (`ferris`)** | Developer laptops (`macOS`/`Linux`) | Single-binary local cache, BES, Web UI, optional local worker (`--worker`), and full CLI. |
| **Server (`ferris-server`)** | Cluster (2 replicas, disk + S3) | REAPI v2 cache & execution, Remote Asset proxy, BES Web UI, MCP server, and warm-job planner. No database. |
| **Worker (`ferris-worker`)** | Autoscaling nodes (`amd64`/`arm64`) | Connects outbound to the server and runs Bazel actions in `bubblewrap` sandboxes. |
| **Runner (`ferris-runner`)** | Ephemeral CI pods | Checkpoints analyzed Bazel servers with CRIU and restores them warm on every CI job. |
| **CLI (`ferris-cli`)** | CI & developer laptops | Lightweight OIDC login, Bazel credential helper, graph publishing, and local MCP bridge for AI agents. |

```mermaid
flowchart LR
    Dev["Laptop (ferris) / CI (Runner + CRIU)"] -->|REAPI v2 + BES| Server["Server (Rust, Disk + S3, No DB)"]
    Server <-->|Outbound + Bubblewrap| Workers["Autoscaling Workers"]
    Server --> UI["Web UI + GitHub Statuses + MCP"]
```

---

### Repositories

| Repository | Description |
| :--- | :--- |
| [**ferrisbuild/ferrisbuild**](https://github.com/ferrisbuild/ferrisbuild) | Core Rust RBE server, worker, CRIU warm-job runner, local `ferris` binary, BES Web UI, MCP server, GitHub Actions, and Helm chart (**MIT**) |
| [**ferrisbuild/homebrew-tap**](https://github.com/ferrisbuild/homebrew-tap) | Official Homebrew formula for `ferris` (`macOS arm64`, `Linux arm64/amd64`) |
| [**Container Images (GHCR)**](https://github.com/orgs/ferrisbuild/packages) | Public multi-arch `ferris-server`, `ferris-worker`, and `ferris-runner-client` images (`linux/amd64`, `linux/arm64`) |

### Free Bazel Courses ([YouTube `@ferrisbuild`](https://www.youtube.com/@ferrisbuild))

Practical Bazel courses with runnable exercises in English and Spanish:

| Course | English | Español |
| :--- | :---: | :---: |
| **Bazel Internals**<br/><sub>Skyframe, Starlark, rules, providers, toolchains</sub> | <a href="https://www.youtube.com/playlist?list=PLXjGLKvER6Ek"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_core_en.gif" alt="Bazel Uncovered (EN)" width="240" /></a><br/>[Watch Course](https://www.youtube.com/playlist?list=PLXjGLKvER6Ek) · [`rules_doc_en`](https://github.com/ferrisbuild/rules_doc_en) | <a href="https://www.youtube.com/playlist?list=PLbEXALGhc34s"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_core_es.gif" alt="Bazel al descubierto (ES)" width="240" /></a><br/>[Ver Curso](https://www.youtube.com/playlist?list=PLbEXALGhc34s) · [`rules_doc_es`](https://github.com/ferrisbuild/rules_doc_es) |
| **Bazel with Go**<br/><sub>Migrating from `go build`, Gazelle, remote cache</sub> | <a href="https://www.youtube.com/playlist?list=PLCVm7BP23FcQ"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_go_en.gif" alt="Bazel with Go (EN)" width="240" /></a><br/>[Watch Course](https://www.youtube.com/playlist?list=PLCVm7BP23FcQ) · [`bazel_go_en`](https://github.com/ferrisbuild/bazel_go_en) | <a href="https://www.youtube.com/playlist?list=PLGi70xtpTgIU"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_go_es.gif" alt="Bazel con Go (ES)" width="240" /></a><br/>[Ver Curso](https://www.youtube.com/playlist?list=PLGi70xtpTgIU) · [`bazel_go_es`](https://github.com/ferrisbuild/bazel_go_es) |
| **Bazel with Java**<br/><sub>Migrating from Maven, JUnit 5, remote cache</sub> | <a href="https://www.youtube.com/playlist?list=PLWaQCI230a6Y"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_java_en.gif" alt="Bazel with Java (EN)" width="240" /></a><br/>[Watch Playlist](https://www.youtube.com/playlist?list=PLWaQCI230a6Y) · [`bazel_java_en`](https://github.com/ferrisbuild/bazel_java_en) | <a href="https://www.youtube.com/playlist?list=PLPECwoUWRAwo"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_java_es.gif" alt="Bazel con Java (ES)" width="240" /></a><br/>[Ver Lista](https://www.youtube.com/playlist?list=PLPECwoUWRAwo) · [`bazel_java_es`](https://github.com/ferrisbuild/bazel_java_es) |

Questions, feedback, or first-run friction? Open a thread in [GitHub Discussions](https://github.com/ferrisbuild/ferrisbuild/discussions).
