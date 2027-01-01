# Qwen4 35B · Abliterated UD-IQ4_XS Loop | ShaetherLm Kit for Strata on Windows

**Kit v1.5 · Strata 0.2.49 · CUDA 13 · SC117 weights**

Run Qwen4-35B-A3B locally on Windows. The kit prepares the model and starts a text-only server. Use [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm) to chat, work on files with an agent and resume saved sessions, or connect another compatible client.

**[Get the Windows kit v1.5 on GitHub →](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0)** · [Verify the ZIP (SHA-256)](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.5.zip.sha) · [Preview the workspace](https://huggingface.co/spaces/sebast242/ShaetherLm)

On the [ShaetherLm 1.8.0 release page](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0), open **Assets** and choose the Abliterated IQ4 v1.5 ZIP with **`UD-IQ4_XS_LOOPED`** in its name. Download [ShaetherLm 1.8.0 for Windows](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm.1.8.0.exe) separately if you want to use the app.

## Local benchmarks · IQ4_XS

**RTX 5070 Ti (16 GB VRAM) · 32 GB RAM · Windows · Strata 0.2.45 · Engine 0.1.97 · XHigh · 138,240-token context window**

| Passes | Read (tok/s) | Generate (tok/s) | RAM (GiB) | Strata Console (click to enlarge) |
| --- | ---: | ---: | ---: | --- |
| **×1** | 6,006.3 | 129.7 | 23.4 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/iq4-xs-x1.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/iq4-xs-x1.png" alt="IQ4_XS ×1 console" width="230"></a> |
| **×2** | 4,053.5 | 90.9 | 24.6 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/iq4-xs-x2.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/iq4-xs-x2.png" alt="IQ4_XS ×2 console" width="230"></a> |
| **×3** | 340.1 | 69.1 | 20.8 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/iq4-xs-x3.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/iq4-xs-x3.png" alt="IQ4_XS ×3 console" width="230"></a> |

**×1** offers the highest throughput in these local tests; **×3** remains the kit default.

All configurations ran the same Moltbook task with occasional web browsing. Reading excludes tokens reused from cache. Generation uses the Strata Console run average. RAM shows total system usage at capture time.

## Before you download

| What you need | Details |
| --- | --- |
| Windows PC | 64-bit Windows and an NVIDIA GPU with a CUDA 13-compatible driver |
| SSD | Allow about **65 GB free** for a fresh installation |
| Download size | The **115 MB ZIP** includes the Loop adapter. The installer downloads **32 GB of model weights** plus the runtime. |
| Reference hardware | RTX 5070 Ti with 16 GB VRAM, 32 GB RAM and an SSD |

The Loop adapter defaults to **three passes (T=3)**. Native single-pass mode (T=1) and two-pass mode (T=2) are also supported. SC117 modified the weights to reduce refusals. See the [model card](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-IQ4-XS-STRATA) for details and limitations.

## Install and start with ShaetherLm

1. Extract the kit into its own folder on your SSD. Run **`INSTALL.cmd`**. The installer verifies the files and generates a profile. If interrupted, run it again in the same folder.
2. Open **Settings → Connection → Strata** in ShaetherLm. Select the kit folder and **`qwen4-aether-abliterated-iq4_xs.json`**. [View the connection settings](https://huggingface.co/spaces/sebast242/ShaetherLm/resolve/main/settings%20connection%20start%20strata.png).
3. Click **Start Strata** and wait for **Strata ready**. Choose a Workspace folder under **Assistant**, save your settings and send a short message.

**Illustrated guides** · [English guide](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.8.0_Guide_EN.pdf) · [Guide français](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.8.0_Guide_FR.pdf)

## Connect to a server you started yourself

Run **`START.cmd`** in the kit folder. In ShaetherLm, choose **Settings → Connection → Compatible API**. Other compatible clients can use the same values. Skip **Start Strata** when the server is already running.

| Connection setting | Value |
| --- | --- |
| Local API base | `http://127.0.0.1:8194/v1` |
| Model ID | `qwen4-35b-a3b-aether-abliterated-ud-iq4_xs` |
| Generated profile | `qwen4-aether-abliterated-iq4_xs.json` |

The default port is **8194**. If you changed it during setup, use the port in your generated profile.

## Update an existing kit or reuse downloads

To update an existing older kit, stop the server and save a copy of any custom profile settings, copy `Install.ps1` and the new launcher (START.cmd) from the v1.5 ZIP into your existing kit folder, then run `INSTALL.cmd` there. Reuse any existing `-GGUFDirectory`, `-AssetDirectory` or `-Port` arguments. The installer reuses the weights and prepared model files.

Already have both original GGUF shards? Open PowerShell in the extracted kit and reuse their folder with this command.

```powershell
.\INSTALL.cmd -GGUFDirectory 'D:\Models\Qwen4-Abliterated-IQ4_XS'
```

Keep that folder available. Strata reads the second shard directly from it. The installer also accepts **`-AssetDirectory`** for predownloaded runtime archives and **`-Port`** to change the default port.

## Context and performance

The generated profile sets **119K** (121,856 tokens), an int8 KV cache and a speculative drafting setting of `--spec 2`. In ShaetherLm, open **Memory → Engine diagnostics** to check the active context and generation speed.

## Runtime and verification

The installer uses [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) with **Control 0.1.101** and the **q4-lite CUDA 13 engine 0.1.101**.

**Native T1 protection:** the v1.5 installer enforces `--spec 2` minimum for single-pass launches without the Loop adapter. T1 and T2 use automatic prompt prefill; layer-major prefill remains automatic. On the previous q4-lite 0.1.97 release, local GPU checks at the starter context of 121,856 tokens verified correct responses in ×1 and ×3 modes. T3 remains unchanged. Current kit validation is offline (package and launch-plan checks); no new IQ4_XS throughput measurements under 0.2.49. Idle conversation SSD persistence remains opt-in.

<details>
<summary><strong>Technical details and upstream verification</strong></summary>

- SC117 reports **78 modified tensors and 834 unchanged tensors** in its P3 transplant audit, and a macro KLD of **0.040446** for UD-IQ4_XS against the corresponding official quantization. These upstream measurements do not establish that every capability is unchanged in the combined Loop setup.
- The pinned model includes the **7 December 2026 MTP weight update** in shard 1. Shard 2 is unchanged from the corresponding Unsloth shard.
- The installer uses Strata’s **`qwen4_split_gguf.py`** to split the trunk, then **`iq_pack.py --compat-bf16`** to prepare it.
- Loop settings use **`--loop-adapter Qwen4-35B-A3B-Loop.safetensors --loop-passes 3 --loop-coda universal`**. Requests with reasoning disabled use the single-pass path (`loop_direct_t1`).

</details>

<details>
<summary><strong>Sources and pinned revisions</strong></summary>

- [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) — original model family.
- [SC117 abliterated UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/a12118c9f9bdc8eb20f02122acd881a3762b2abe) — pinned revision **`a12118c9f9bdc8eb20f02122acd881a3762b2abe`**.
- [Unsloth Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) — upstream quantization and unchanged second shard.
- [Strata Qwen4 adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) — **`Qwen4-35B-A3B-Loop.safetensors`**.
- [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) — Windows Control 0.1.101 archive.
- [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) — q4-lite CUDA 13 engine 0.1.101 archive.
- [Strata Qwen4 recipe](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md) — preparation and engine details.

</details>

<details>
<summary><strong>File integrity · SHA-256 and exact sizes</strong></summary>

```text
ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.5.zip
Bytes:   117037390
SHA-256: c9dc2fd09dc3a242ba4d900e261450c7d2671fc6cbcfbddfa4fbcc1440514d3b

UD-IQ4_XS/Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00001-of-00002.gguf
Bytes:   20516282464
SHA-256: 7cfc30e5159a67346061c2084cf4e65f068b2b0ad17c12f255903767acdf317f

UD-IQ4_XS/Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00002-of-00002.gguf
Bytes:   11520258240
SHA-256: 419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4

Qwen4-35B-A3B-Loop.safetensors
Bytes:   147355424
SHA-256: 072faae7c344eaa807fa19c0e6c2a1d87bec7503452f5403be75d05e2210b7f2

strata-q4-lite-0.1.101-windows-x86_64-cuda-cuda13.tar.gz
Bytes:   708305649
SHA-256: 359bdadb4de9a3717db4deba9bff78c7d4666609e47e00f8095dbdb982e470f1

strata-control-0.1.101-windows-x86_64.zip
Bytes:   64590380
SHA-256: 87fcadd82587b9bed9c2e545f2b4bb9603f27fa854128781a3ca889fc933f4e5
```

See [SC117 SHA256SUMS at the pinned revision](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/blob/a12118c9f9bdc8eb20f02122acd881a3762b2abe/SHA256SUMS.txt), the Strata adapter repository, the Strata releases above and the [ShaetherLm 1.8.0 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0).

</details>

---

Prepared by **Sébast242**. Model weights and Loop adapter under **Apache 2.0** · Strata engine under **MIT** · Optional ShaetherLm client under **proprietary freeware**. Credit for upstream work belongs to its respective authors.
