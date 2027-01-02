<p align="center">
  <img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/ferrisbuild-hero.gif" alt="FerrisBuild animated 3D logo" width="220" height="220" />
</p>

<h1 align="center">FerrisBuild</h1>

<p align="center">
  <strong>Managed Bazel Remote Execution, Cache, BES, and CRIU-warm CI jobs, written in Rust.</strong><br/>
  Zero RBE clusters to operate, zero external database, zero per-seat fees. Built for Bazel teams that want fast, observable builds locally and in FerrisBuild Cloud.
</p>

<p align="center">
  <a href="https://github.com/ferrisbuild/releases/releases"><img src="https://img.shields.io/github/v/release/ferrisbuild/releases?label=release&color=F54A00" alt="Latest release" /></a>
  <a href="https://ferris.build"><img src="https://img.shields.io/badge/web-ferris.build-F54A00" alt="ferris.build" /></a>
  <a href="https://app.ferris.build"><img src="https://img.shields.io/badge/UI-app.ferris.build-F54A00" alt="FerrisBuild Cloud UI" /></a>
  <a href="https://github.com/apps/ferrisbuild"><img src="https://img.shields.io/badge/GitHub%20App-ferrisbuild-24292f" alt="FerrisBuild GitHub App" /></a>
  <a href="https://github.com/orgs/ferrisbuild/packages"><img src="https://img.shields.io/badge/GHCR-multi--arch-0f172a" alt="Multi-arch GHCR images" /></a>
  <a href="https://www.youtube.com/@ferrisbuild"><img src="https://img.shields.io/badge/YouTube-%40ferrisbuild-FF0000" alt="FerrisBuild YouTube Courses" /></a>
</p>

---

### Try It in 30 Seconds (Homebrew)

Install the unified `ferris` binary (local cache, remote downloader, BES Web UI, optional local worker, AXL task runner, and cloud OIDC CLI) on macOS (`arm64`) or Linux (`arm64`, `amd64`):

```bash
brew install ferrisbuild/tap/ferris
ferris start --worker
ferris env --write
bazel build --config=ferris-rbe //...
ferris ui
```

> Prefer cache + BES only as a background service? Run `brew services start ferris` and build with `bazel build --config=ferris //...`. See [`docs/local.md`](https://github.com/ferrisbuild/releases/blob/main/docs/local.md) and [`homebrew-tap`](https://github.com/ferrisbuild/homebrew-tap).

### Use in GitHub Actions (OIDC, Zero Secrets)

Add `try-import %workspace%/.bazelrc.ferris` to your `.bazelrc`, then enable BES, remote cache, or remote execution on FerrisBuild Cloud with short-lived GitHub OIDC tokens:

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: actions/checkout@v4
  - uses: ferrisbuild/releases/github/setup@v5.0.0
    with:
      tenant: gh-your-repo
      version: v5.0.0
      sha256: <archive-sha256>
      remote-cache: true
  - run: bazel test //...
```

Full setup options (`remote-execution`, `remote-downloader`, `graph`, and CRIU-warm runners via `github/prepare`) are in [`docs/github.md`](https://github.com/ferrisbuild/releases/blob/main/docs/github.md).

---

### Design Principles

FerrisBuild is a Rust implementation of Bazel's Remote Execution API v2, Remote Asset, Build Event Service, and CRIU-warm CI runners, designed for effortless local development and fully managed cloud execution:

- **Unified `ferris` CLI (`v5.0.0`):** One binary covers local cache + BES + Web UI (`ferris start`, `ferris ui`), local remote downloader, repository AXL tasks (`ferris build`, `test`, `lint`, `format`, `gazelle`), test analytics (`ferris insights`), OIDC credential helper, and local MCP bridge for coding agents.
- **Warm CI jobs with CRIU (`ferris-runner`):** Avoid repeating cold Bazel analysis on every ephemeral CI pod. A producer keeps an analyzed Bazel server per CI job, checkpoints it with CRIU, and each job pod restores a warm server in seconds.
- **No external database (`ferris-server`):** Two HA replicas backed by local disk and S3 with reference-based garbage collection (`refs`) handle **REAPI v2** (CAS, Action Cache, ByteStream, Execution, Capabilities), **Remote Asset** pull-through caching, **Build Event Service (BES)**, the **Web UI**, and warm-job planning.
- **Autoscaling sandboxed workers (`ferris-worker`):** Workers dial outbound to the server and run actions inside `bubblewrap` sandboxes on `amd64`/`arm64` pools, with optional single-tenant dedicated pools and **AWS PrivateLink** in FerrisBuild Cloud.
- **GitHub Actions & AI-ready observability:** Inspect invocations, timelines, logs, and cache misses in the Web UI, get one-click PR commit status links via the [FerrisBuild GitHub App](https://github.com/apps/ferrisbuild), and let coding agents query build results directly through the built-in **MCP server**.
- **Built strictly for Bazel (zero build-graph lock-in):** Standard Bazel REAPI v2 and BES flags end-to-end, so your `BUILD` and `MODULE.bazel` files stay 100% portable.

---

### Architecture at a Glance

| Component | Where it runs | What it does |
| :--- | :--- | :--- |
| **Unified CLI (`ferris`)** | Developer laptops & CI (`macOS`/`Linux`) | Local cache, remote downloader, BES Web UI, optional local worker (`--worker`), AXL tasks, OIDC credential helper, `ferris insights`, and MCP bridge. |
| **Server (`ferris-server`)** | FerrisBuild Cloud (HA, disk + S3) | REAPI v2 cache & execution, Remote Asset proxy, reference-based S3 GC, BES Web UI, MCP server, and warm-job planner. No external database. |
| **Worker (`ferris-worker`)** | Autoscaling nodes (`amd64`/`arm64`) | Connects outbound to the server and runs Bazel actions in `bubblewrap` sandboxes. |
| **Runner (`ferris-runner`)** | Ephemeral CI pods | Checkpoints analyzed Bazel servers with CRIU and restores them warm on every CI job. |

```mermaid
flowchart LR
    Dev["Laptop (ferris) / CI (Runner + CRIU)"] -->|REAPI v2 + BES| Server["FerrisBuild Cloud (Rust, Disk + S3, No DB)"]
    Server <-->|Outbound + Bubblewrap| Workers["Autoscaling Workers"]
    Server --> UI["Web UI + GitHub Statuses + MCP"]
```

---

### Repositories

| Repository | Description |
| :--- | :--- |
| [**releases**](https://github.com/ferrisbuild/releases) | Official `ferris` release binaries (`v5.0.0`), GitHub Actions (`github/setup`, `github/prepare`), and documentation |
| [**homebrew-tap**](https://github.com/ferrisbuild/homebrew-tap) | Official Homebrew formula for `ferris` (`macOS arm64`, `Linux arm64/amd64`) |
| [**rules_vite**](https://github.com/ferrisbuild/rules_vite) | Vite build, Vitest test, dev server, and node CLI rules for Bazel with bzlmod |
| [**rules_podman**](https://github.com/ferrisbuild/rules_podman) | Bazel rules and bzlmod toolchain for running containers and Kubernetes manifests with Podman |
| [**rules_electron**](https://github.com/ferrisbuild/rules_electron) | Hermetic Bazel rules for packaging Electron applications with electron-builder |
| [**rules_thrift**](https://github.com/ferrisbuild/rules_thrift) | Bazel rules for Apache Thrift and fbthrift (C++, Java, Python, and Gazelle) |
| [**Container Images (GHCR)**](https://github.com/orgs/ferrisbuild/packages) | Multi-arch `ferris-server`, `ferris-worker`, `ferris-runner-client`, and `ferris-ci-runner` images (`linux/amd64`, `linux/arm64`) |

### Free Bazel Courses ([YouTube `@ferrisbuild`](https://www.youtube.com/@ferrisbuild))

Practical Bazel courses with runnable exercises in English and Spanish:

| Course | English | Español |
| :--- | :---: | :---: |
| **Bazel Internals**<br/><sub>Skyframe, Starlark, rules, providers, toolchains</sub> | <a href="https://www.youtube.com/playlist?list=PLXjGLKvER6Ek"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_core_en.gif" alt="Bazel Uncovered (EN)" width="240" /></a><br/>[Watch Course](https://www.youtube.com/playlist?list=PLXjGLKvER6Ek) · [`rules_doc_en`](https://github.com/ferrisbuild/rules_doc_en) | <a href="https://www.youtube.com/playlist?list=PLbEXALGhc34s"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_core_es.gif" alt="Bazel al descubierto (ES)" width="240" /></a><br/>[Ver Curso](https://www.youtube.com/playlist?list=PLbEXALGhc34s) · [`rules_doc_es`](https://github.com/ferrisbuild/rules_doc_es) |
| **Bazel with Go**<br/><sub>Migrating from `go build`, Gazelle, remote cache</sub> | <a href="https://www.youtube.com/playlist?list=PLCVm7BP23FcQ"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_go_en.gif" alt="Bazel with Go (EN)" width="240" /></a><br/>[Watch Course](https://www.youtube.com/playlist?list=PLCVm7BP23FcQ) · [`bazel_go_en`](https://github.com/ferrisbuild/bazel_go_en) | <a href="https://www.youtube.com/playlist?list=PLGi70xtpTgIU"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_go_es.gif" alt="Bazel con Go (ES)" width="240" /></a><br/>[Ver Curso](https://www.youtube.com/playlist?list=PLGi70xtpTgIU) · [`bazel_go_es`](https://github.com/ferrisbuild/bazel_go_es) |
| **Bazel with Java**<br/><sub>Migrating from Maven, JUnit 5, remote cache</sub> | <a href="https://www.youtube.com/playlist?list=PLWaQCI230a6Y"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_java_en.gif" alt="Bazel with Java (EN)" width="240" /></a><br/>[Watch Course](https://www.youtube.com/playlist?list=PLWaQCI230a6Y) · [`bazel_java_en`](https://github.com/ferrisbuild/bazel_java_en) | <a href="https://www.youtube.com/playlist?list=PLPECwoUWRAwo"><img src="https://raw.githubusercontent.com/ferrisbuild/.github/main/assets/courses/course_java_es.gif" alt="Bazel con Java (ES)" width="240" /></a><br/>[Ver Curso](https://www.youtube.com/playlist?list=PLPECwoUWRAwo) · [`bazel_java_es`](https://github.com/ferrisbuild/bazel_java_es) |

Questions, feedback, or interested in a FerrisBuild Cloud pilot? Visit [ferris.build](https://ferris.build) or open an issue in [`ferrisbuild/releases`](https://github.com/ferrisbuild/releases/issues).
