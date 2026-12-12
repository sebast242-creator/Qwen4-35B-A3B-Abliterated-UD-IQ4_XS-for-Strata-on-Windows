<div align="center">

# Qwen4 35B · Abliterated IQ4_XS Loop

**Windows kit · SC117 weights · Strata 0.2.30 · Three-pass reasoning**

Run SC117’s abliterated Qwen4 locally with the Strata Loop adapter and MTP speculative drafting. Connect ShaetherLm or another compatible client to your local server.

**[Download kit v1.0 · ZIP ↓](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip)** · [Kit SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip.sha)

**[Discover ShaetherLm for Windows ↗](https://github.com/sebast242-creator/ShaetherLm)** · [Download the ShaetherLm app](https://github.com/sebast242-creator/ShaetherLm/releases/tag/v1.4.3)

</div>

> **Quick start:** download the kit, extract it to an SSD and run `INSTALL.cmd`. The ZIP is about **117 MB**; installation downloads the model weights and required runtime separately.

## What’s in this setup

| Component | Configuration |
| --- | --- |
| **Model** | SC117’s **Qwen4-35B-A3B abliterated UD-IQ4_XS**, using its P3 tensor transplant. |
| **Loop adapter** | **3 recurrent passes** with reasoning enabled; requests with reasoning disabled use the standard single pass. |
| **MTP drafting** | Enabled with **`--spec 2`**, using the updated MTP weights included in the pinned model revision. |
| **Runtime** | **Strata 0.2.30** · CUDA 13 engine **0.1.79** · Control **0.1.79** · expert profile. |
| **Serving mode** | Local, **text-only** Qwen4 engine path. |

SC117 supplies the modified weights; Strata supplies the Loop adapter and inference engine. The kit prepares the original GGUF shards and creates a connection profile. The model weights are under **Apache 2.0**; the optional ShaetherLm app has its own freeware license.

## Install on Windows

Use **64-bit Windows**, an NVIDIA GPU with a current **CUDA 13-compatible driver**, and an SSD. Allow about **65 GB of free SSD space** for a fresh installation. The two original model shards total **32.0 GB / 29.8 GiB**; the runtime and prepared files need additional space.

1. **Extract the ZIP** into a dedicated folder on your SSD.
2. **Run `INSTALL.cmd`.** The ZIP includes the official Loop adapter. The installer downloads the two GGUF shards, the CUDA 13 engine and the Control pack, then verifies each asset’s size and SHA-256. If interrupted, run the installer again in the same folder.
3. **Choose one launch method:** start from ShaetherLm, or run the kit’s launcher as described below.

Already have both original GGUF shards? Open PowerShell in the extracted kit and reuse their folder:

```powershell
.\INSTALL.cmd -GGUFDirectory 'D:\Models\Qwen4-Abliterated-IQ4_XS'
```

Keep that folder available: Strata reads the second shard directly from it. The installer also accepts **`-AssetDirectory`** for predownloaded runtime archives and **`-Port`** to change the default port.

To update an existing **v1.0** kit, close its server, copy `Install.ps1` from the updated ZIP into your existing kit folder, then run `INSTALL.cmd` there. Reuse any existing `-GGUFDirectory`, `-AssetDirectory` or `-Port` arguments. The installer reuses the weights and prepared model files.

## Start and connect

**From ShaetherLm:** open **Settings → Connection → Strata**, select the installed kit folder and **`qwen4-aether-abliterated-iq4_xs.json`**, then click **Start Strata**.

**From the kit:** run **`START.cmd`**. Use one launch method at a time.

| Connection setting | Value |
| --- | --- |
| Local API base | `http://127.0.0.1:8194/v1` |
| Model ID | `qwen4-35b-a3b-aether-abliterated-ud-iq4_xs` |
| Generated profile | `qwen4-aether-abliterated-iq4_xs.json` |

The standard IQ4_XS Loop kit uses port **8185**; this kit uses **8194** to avoid a default port conflict. Running multiple servers still requires enough available memory.

**[Get ShaetherLm 1.4.3](https://github.com/sebast242-creator/ShaetherLm/releases/latest)** · [Explore the workspace](https://huggingface.co/spaces/sebast242/ShaetherLm) · [Hugging Face model card](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-IQ4-XS-STRATA)

## Current reference configuration

| Hardware / setting | Maintainer’s configuration |
| --- | --- |
| GPU | **RTX 5070 Ti · 16 GB VRAM** |
| System memory & storage | **32 GB RAM · SSD** |
| Configured context window | **133K** |
| Reasoning / Loop | **XHIGH · 3 passes** |
| Cache / drafting | **KV int8 · MTP enabled** |
| Reported generation speed | **Around 60 tokens/s** in a local three-pass run |

**133K is the maintainer’s current context setting.** The generation figure comes from a run before the engine update. Performance with 0.1.79 remains to be measured. Startup, prompt processing and generation are different phases. Total response time depends on prompt length, cache reuse, settings and hardware.

<details>
<summary><strong>Technical details and upstream verification</strong></summary>

- SC117 reports **78 modified tensors and 834 unchanged tensors** in its P3 transplant audit, and a macro KLD of **0.040446** for UD-IQ4_XS against the corresponding official quantization. These upstream measurements do not establish that every capability is unchanged in the combined Loop setup.
- The pinned model includes the **7 December 2026 MTP weight update** in shard 1. Shard 2 is unchanged from the corresponding Unsloth shard.
- The installer uses Strata’s **`qwen4_split_gguf.py`** to split the trunk, then **`iq_pack.py --compat-bf16`** to prepare it.
- Loop configuration: **`--loop-adapter Qwen4-35B-A3B-Loop.safetensors --loop-passes 3 --loop-coda universal`**. Requests with reasoning disabled use the single-pass path (`loop_direct_t1`).

</details>

<details>
<summary><strong>Sources and pinned revisions</strong></summary>

- [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) — original model family.
- [SC117 abliterated UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/a12118c9f9bdc8eb20f02122acd881a3762b2abe) — pinned revision **`a12118c9f9bdc8eb20f02122acd881a3762b2abe`**.
- [Unsloth Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) — upstream quantization and unchanged second shard.
- [Strata Qwen4 adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) — **`Qwen4-35B-A3B-Loop.safetensors`**.
- [Strata 0.2.30 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.30) — CUDA 13 engine **`strata-q4-lite-0.1.79-windows-x86_64-cuda-cuda13.tar.gz`** and Control **`strata-control-0.1.79-windows-x86_64.zip`**.
- [Strata Qwen4 recipe](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md) — preparation and engine details.

</details>

<details>
<summary><strong>File integrity · SHA-256 and exact sizes</strong></summary>

```text
ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip
Bytes:   117037372
SHA-256: 782fd29533d10c75ac743c329ed3baf44c749b3490ec15843b844960582dbf9e

UD-IQ4_XS/Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00001-of-00002.gguf
Bytes:   20516282464
SHA-256: 7cfc30e5159a67346061c2084cf4e65f068b2b0ad17c12f255903767acdf317f

UD-IQ4_XS/Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00002-of-00002.gguf
Bytes:   11520258240
SHA-256: 419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4

Qwen4-35B-A3B-Loop.safetensors
Bytes:   147355424
SHA-256: 072faae7c344eaa807fa19c0e6c2a1d87bec7503452f5403be75d05e2210b7f2

strata-q4-lite-0.1.79-windows-x86_64-cuda-cuda13.tar.gz
Bytes:   756392366
SHA-256: b0c3e95ac45bc3dd25aa7139e426fb53cc9fbbe9b3ca7d05f73c95d927d90425

strata-control-0.1.79-windows-x86_64.zip
Bytes:   63715634
SHA-256: 4030f65db047f78a5eb07c308122b5744243692dd8a9a1df17ef3735d90ea4a5
```

Sources: [SC117 SHA256SUMS at the pinned revision](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/blob/a12118c9f9bdc8eb20f02122acd881a3762b2abe/SHA256SUMS.txt), the Strata adapter repository, the Strata v0.2.30 release assets and the ShaetherLm v1.4.3 release asset.

</details>

---

Prepared by **Sébast242**. Model weights and Loop adapter: **Apache 2.0** · Strata engine: **MIT** · Optional ShaetherLm client: **proprietary freeware**. Credit for upstream work belongs to its respective authors.
