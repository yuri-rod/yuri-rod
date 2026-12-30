# Yuri Barreira

**Cloud Platform | Databricks, GCP & DevOps**

I build automation for cloud and data platforms, plus Python services and tools that make developers' lives easier. I started out hands-on in 24/7 telecom datacenters and now work mostly with Databricks on GCP, always focused on making production easier to deploy, debug, and recover when things go sideways.

Day to day that means Terraform, Python, FastAPI, Databricks Apps, Lakeflow Jobs, and CI/CD. On my own time, I tinker with practical stuff around data processing, recovery, and coding-agent workflows.

## Merged upstream

### [MLX Forge #110](https://github.com/dgrauet/mlx-forge/pull/110) · Native 5-bit and 6-bit Quantization

I added 5-bit and 6-bit weight conversion for Apple Silicon. In my [LTX-2.5 22B benchmark](https://github.com/dgrauet/mlx-forge/pull/110#issue-6537436813), the DiT weights took **15.96 GB at Q6** compared with **20.59 GB at Q8**, a **22.5% reduction on disk**. The [maintainer added tests](https://github.com/dgrauet/mlx-forge/pull/110#issuecomment-7670663391) covering 12 combinations of bit width and group size.

[Merged Dec 13, 2026 · `02e3507`](https://github.com/dgrauet/mlx-forge/commit/02e3507a89d584cf4823c9afa56d61fbca345486) · [Approval](https://github.com/dgrauet/mlx-forge/pull/110#pullrequestreview-6319298967) · [PR CI 7/7](https://github.com/dgrauet/mlx-forge/actions/runs/49099083770) · [Main CI 7/7](https://github.com/dgrauet/mlx-forge/actions/runs/49099438726)

<details>
<summary>Português</summary>

Implementei suporte à quantização de 5 e 6 bits no pipeline de conversão do MLX Forge, ampliando as opções de otimização de modelos para Apple Silicon. A contribuição foi incorporada ao upstream após revisão colaborativa com o mantenedor, com cobertura de 12 combinações de quantização e sete jobs de CI aprovados.

</details>

### [LTX-2-MLX #246](https://github.com/dgrauet/ltx-2-mlx/pull/246) · Mixed-precision video on Apple Silicon

I added per-layer mixed-precision loading and low-memory LoRA support. The [maintainer ran 425 tests](https://github.com/dgrauet/ltx-2-mlx/pull/246#pullrequestreview-6169980348) on an M2 Pro. My mixed LTX-2.5 DiT takes about 13.20 GB on disk, down from 20.59 GB at Q8.

I then tested whether calibrating on 64 prompts instead of 8 would improve video fidelity at the same size. Across 24 held-out prompts, video cosine against BF16 changed by **−0.000180**. The 95% interval included zero and fell short of my +0.010 target. [Results and paired scores](https://huggingface.co/mlx-community/LTX-2.5-22B-Distilled-DiT-MXFP4-6bit-8bit-Calibrated/blob/main/benchmarks/rope-2026-12-30.md)

[Merged Dec 22, 2026 · `55f5fc2`](https://github.com/dgrauet/ltx-2-mlx/commit/55f5fc2bc3a85e2fe3793e18590fceffc8048cdd)

## Under review

### [LTX-2-MLX #258](https://github.com/dgrauet/ltx-2-mlx/pull/258) · FP32 Test Isolation on Apple M5 Pro

I isolated LoRA and checkpoint swap tests affected by TF32 rounding. In my [M5 Pro validation](https://github.com/dgrauet/ltx-2-mlx/pull/258#issue-6982377294), **all 32 focused tests passed**, up from 28. All **194 related regression tests** passed too. The patch keeps the original references, assertions, tolerances and production code unchanged.

Awaiting maintainer review and workflow approval · [`c7359d2`](https://github.com/dgrauet/ltx-2-mlx/commit/c7359d240d294e3ef8ea96faa78f5fbe4d37ccdb) · [Automated review](https://github.com/dgrauet/ltx-2-mlx/pull/258#pullrequestreview-6320596333) · [CI](https://github.com/dgrauet/ltx-2-mlx/actions/runs/49126708144) · [Relock workflow](https://github.com/dgrauet/ltx-2-mlx/actions/runs/49126708113)

<details>
<summary>Português</summary>

Investiguei falhas de precisão numérica em testes de LoRA e checkpoint swapping no Apple M5 Pro. Desenvolvi uma solução isolada para controlar a influência de TF32, preservando as referências, tolerâncias e assertions originais. A validação publicada no PR demonstra a resolução das quatro falhas investigadas, sem novas regressões reportadas ou alterações no código de produção.

</details>

## Projects I maintain

### [Subzero](https://github.com/yuri-rod/subzero) · Managed Ollama Process Lifecycle

Subzero cleans up, validates and translates subtitles with a persistent SQLite worker queue. I replaced `launchd` with a child process that Subzero manages directly. After a restart, it checks the saved process records before stopping an Ollama instance.

[On `main` since Dec 15, 2026 · `bd1bbf0`](https://github.com/yuri-rod/subzero/commit/bd1bbf0bc59425595c7415582e04320d49b98b7a) · [Lifecycle tests](https://github.com/yuri-rod/subzero/blob/bd1bbf0bc59425595c7415582e04320d49b98b7a/tests/test_compute.py) · [CI run](https://github.com/yuri-rod/subzero/actions/runs/49531607363)

<details>
<summary>Português</summary>

Refatorei o gerenciamento do ciclo de vida do Ollama no Subzero, substituindo a dependência de launchd por controle direto de processos, registro de ownership e recuperação de estado após reinicializações.

</details>

| Project | What it does |
| --- | --- |
| [MLX RenderPauser](https://github.com/yuri-rod/mlx-render-pauser) | Lets you pause and resume local MLX video renders, keep track of queued shots, and pick back up after restarting the controller. |
| [Agent Safepoint](https://github.com/yuri-rod/agent-safepoint) | Checkpoints for Rust workspaces, with content verification before you restore. Brings your files back without touching Git history. |
| [CRM ETL Toolkit](https://github.com/yuri-rod/crm-etl-toolkit) | Cleans and validates CSV/XLSX contacts through a local FastAPI workflow. Comes with a synthetic pipeline example that runs without a CRM account. |
| [Backchannel](https://github.com/yuri-rod/backchannel) | A Python standard-library bridge for reading local coding-agent sessions and queuing replies, with token authentication, upload limits, and workspace-scoped discovery. |

## Apple Silicon and macOS

- **[SVT-AV2 reconstruction polling](https://github.com/yuri-rod/SVT-AV2/commit/1643f4e9869feac54d933132d96bb057567ba20c)** (my fork). I traced a busy loop in the encoder CLI when writing reconstructed frames with `-o`. On my M5 Pro, letting the CLI sleep for 1 ms when both output queues were idle cut median CPU time by **36% and 43%** on two 24-frame clips. The bitstreams and reconstructed frames matched byte for byte. Elapsed time was about the same.
- **Muse Glimmer 1.5 30B MLX 4-bit** ([model](https://huggingface.co/yuri-rod/Muse-Glimmer-1.5-30B-Uncensored-MLX-4bit)): converted a 30B dense multimodal model to MLX affine 4-bit G64, 5.243 bpw with the vision tower left in BF16, 19.5 GB across four shards on an M5 Pro. The measurement was the hard part. The omlx bench reported 124 tok/s through Splash where a direct request gave 55, because engines batch SSE chunks differently, so I rebuilt the harness to count `completion_tokens` from the stream usage block. mlx-vlm 0.8.5 also drops `use_ij_pos_encoding` for this family at convert time, a bug that only shows up on non-square images. The abliteration survived RTN 4-bit with no refusal creep at low or xhigh effort, so the mixed 4/6-bit fallback went unused. Head to head against a 35B-A3B MoE on the same box, the MoE decoded 90 vs 57 tok/s because only 3B params are active per token.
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
