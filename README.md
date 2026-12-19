# Yuri Barreira

**Cloud Platform | Databricks, GCP & DevOps**

I build automation for cloud and data platforms, plus Python services and tools that make developers' lives easier. I started out hands-on in 24/7 telecom datacenters and now work mostly with Databricks on GCP, always focused on making production easier to deploy, debug, and recover when things go sideways.

Day to day that means Terraform, Python, FastAPI, Databricks Apps, Lakeflow Jobs, and CI/CD. On my own time, I tinker with practical stuff around data processing, recovery, and coding-agent workflows.

## Stuff I've built

| Project | What it does |
| --- | --- |
| [MLX RenderPauser](https://github.com/yuri-rod/mlx-render-pauser) | Lets you pause and resume local MLX video renders, keep track of queued shots, and pick back up after restarting the controller. |
| [Subzero](https://github.com/yuri-rod/subzero) | Cleans up, validates, and translates subtitles, with a persistent SQLite worker queue, restart recovery, and regression tests for cleanup failures and file permissions. |
| [Agent Safepoint](https://github.com/yuri-rod/agent-safepoint) | Checkpoints for Rust workspaces, with content verification before you restore. Brings your files back without touching Git history. |
| [CRM ETL Toolkit](https://github.com/yuri-rod/crm-etl-toolkit) | Cleans and validates CSV/XLSX contacts through a local FastAPI workflow. Comes with a synthetic pipeline example that runs without a CRM account. |
| [Backchannel](https://github.com/yuri-rod/backchannel) | A Python standard-library bridge for reading local coding-agent sessions and queuing replies, with token authentication, upload limits, and workspace-scoped discovery. |

## Apple Silicon and macOS

- **[LTX-2-MLX #246](https://github.com/dgrauet/ltx-2-mlx/pull/246)** (open): loads mixed-precision video checkpoints on Apple Silicon, including 5- and 6-bit affine weights and MXFP/NVFP, while keeping LoRA support in low-memory streaming. In my M5 Pro benchmark, the mixed-precision LTX-2.5 DiT checkpoint went from 20.59 GB (Q8) to 13.20 GB, about 36% smaller on disk. The [maintainer independently ran 425 tests](https://github.com/dgrauet/ltx-2-mlx/pull/246#pullrequestreview-6169980348) on an M2 Pro.
- **[MLX Forge #110](https://github.com/dgrauet/mlx-forge/pull/110)** (Merged) added 5- and 6-bit checkpoint conversion for the LTX-2-MLX loader. All seven checks passed [on the PR](https://github.com/dgrauet/mlx-forge/actions/runs/49099083770) and [on `main`](https://github.com/dgrauet/mlx-forge/actions/runs/49099438726) at [`02e3507`](https://github.com/dgrauet/mlx-forge/commit/02e3507a89d584cf4823c9afa56d61fbca345486).
- **Qt Base** (merged): fixed [accessible interface lifetime](https://github.com/qt/qtbase/commit/b74d6cb3c5e8418602494ae549b60839d88ef858) (shipped in Qt 6.12.1), [stale Cocoa elements](https://github.com/qt/qtbase/commit/0555d48cf41757b771dc17991e92bf26d5736f53), and [table cells without a view row](https://github.com/qt/qtbase/commit/88ec483ce84d7bb2ac3fd3dd9c275bba2de633e3). A few more changes on Qt's development branch cover [element destruction notifications](https://github.com/qt/qtbase/commit/9c259cf2baeeb0b9e558339b209e9d412904f2c1), [parent lookup for retained placeholder cells](https://github.com/qt/qtbase/commit/c3924876675a3e41d46a05c2831148fd1ff71119), and [reliable window focus in accessibility tests](https://github.com/qt/qtbase/commit/522d5250f9831311a5d8dd15ce7e9873cc7b1a50).
- **qBittorrent** (closed without merge): prototyped a [post-packaging macOS DMG smoke test #25048](https://github.com/qbittorrent/qBittorrent/pull/25048) and proposed a [workaround for the first-run Cocoa dialog crash #24937](https://github.com/qbittorrent/qBittorrent/pull/24937).
- **[Smart TV Remote #3](https://github.com/yuri-rod/smart-tv-remote-swift/pull/3)** (merged in my project): builds `arm64` and `x86_64` separately and checks both slices before packaging the universal macOS binary.

## Contributions to other projects

- **[Fly.io CLI #5309](https://github.com/superfly/flyctl/pull/5309)** (shipped in [flyctl v0.5.6](https://github.com/superfly/flyctl/releases/tag/v0.5.6)): validates Tigris bucket names before creation and explains which naming rule failed.
- **[Next.js #100391](https://github.com/vercel/next.js/pull/100391)** (open): narrows Turbopack's file tracing for workspace WASM imports. In the reporter's reproduction, the fix cut trace entries from 5,404 down to 127.
- **[Databricks Terraform Provider #6091](https://github.com/databricks/terraform-provider-databricks/pull/6091)** (open): fixes replacement planning when budget filters change, with 17 regression cases covering Terraform resource diffs.
- **[Railpack #772](https://github.com/railwayapp/railpack/pull/772)** (open): keeps the pinned Gradle version instead of silently resolving a different release.

---

[LinkedIn](https://www.linkedin.com/in/yuribarreira/) · [Upstream PR history](https://github.com/pulls?q=is%3Apr+author%3Ayuri-rod+-user%3Ayuri-rod) · [More repositories](https://github.com/yuri-rod?tab=repositories)
