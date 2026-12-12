# Yuri Barreira

**Cloud Platform | Databricks, GCP & DevOps Analyst**

I build cloud and data-platform automation, Python services, and developer tools. My background runs from hands-on, 24/7 telecom datacenters to Databricks on GCP, with a focus on making production work easier to deploy, troubleshoot, and recover.

At work, that means Terraform, Python, FastAPI, Databricks Apps, Lakeflow Jobs, and CI/CD. In my public projects, I work on practical problems around data processing, recovery, and coding-agent workflows.

## Selected projects

| Project | What I built |
| --- | --- |
| [MLX RenderPauser](https://github.com/yuri-rod/mlx-render-pauser) | Pause and resume local MLX video renders, track queued shots, and reattach after restarting the controller. |
| [Subzero](https://github.com/yuri-rod/subzero) | Subtitle cleanup, validation and translation with a persistent SQLite worker queue, restart recovery and regression tests for cleanup failures and file permissions. |
| [Agent Safepoint](https://github.com/yuri-rod/agent-safepoint) | Rust workspace checkpoints with content verification before restoration. Restores files without rewriting Git history. |
| [CRM ETL Toolkit](https://github.com/yuri-rod/crm-etl-toolkit) | CSV/XLSX contact cleaning and validation with a local FastAPI workflow. A synthetic pipeline example runs without a CRM account. |
| [Backchannel](https://github.com/yuri-rod/backchannel) | A Python standard-library bridge for reading local coding-agent sessions and queuing replies, with token authentication, upload limits and workspace-scoped discovery. |

## Apple Silicon and macOS

- [LTX-2-MLX #246](https://github.com/dgrauet/ltx-2-mlx/pull/246) (open): load mixed-precision video checkpoints on Apple Silicon, including 5- and 6-bit affine weights and MXFP/NVFP, while preserving LoRA support in low-memory streaming. In my M5 Pro benchmark, the mixed-precision LTX-2.5 DiT checkpoint went from 20.59 GB (Q8) to 13.20 GB, about 36% smaller on disk. The [maintainer independently ran 425 tests](https://github.com/dgrauet/ltx-2-mlx/pull/246#pullrequestreview-6169980348) on an M2 Pro.
- [MLX Forge #110](https://github.com/dgrauet/mlx-forge/pull/110) (open): add 5- and 6-bit checkpoint conversion, the companion change to the LTX-2-MLX loader.
- **Qt Base (merged):** Authored macOS accessibility fixes for the lifetime of accessible interfaces, [stale Cocoa elements](https://github.com/qt/qtbase/commit/0555d48cf41757b771dc17991e92bf26d5736f53), and [table cells without a view row](https://github.com/qt/qtbase/commit/88ec483ce84d7bb2ac3fd3dd9c275bba2de633e3). The [interface lifetime fix](https://github.com/qt/qtbase/commit/b74d6cb3c5e8418602494ae549b60839d88ef858) shipped in Qt 6.12.1.
- [qBittorrent #25048](https://github.com/qbittorrent/qBittorrent/pull/25048) (closed without merge): prototyped a post-packaging macOS DMG smoke test covering app startup, runtime dependencies, and clean shutdown.
- [Smart TV Remote #3](https://github.com/yuri-rod/smart-tv-remote-swift/pull/3) (merged in my project): build arm64 and x86_64 separately and verify both slices before packaging the universal macOS binary.

## Upstream contributions
- [Databricks Terraform Provider #6091](https://github.com/databricks/terraform-provider-databricks/pull/6091) (open): fix replacement planning for budget filter changes, with 17 regression cases covering Terraform resource diffs.
- [Railpack #772](https://github.com/railwayapp/railpack/pull/772) (open): preserve the pinned Gradle version instead of silently resolving a different release.

[LinkedIn](https://www.linkedin.com/in/yuribarreira/) · [More repositories](https://github.com/yuri-rod?tab=repositories)
