# Qwen4 35B A3B Abliterated UD-IQ4_XS Looped for Strata on Windows

> **Download the kit (v1.0 ZIP):**
> - [Download directly](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip) (~117 MB)
> - or via the [ShaetherLm release 1.4.2 page](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.4.2)

Windows setup kit for the **SC117 Qwen4-35B-A3B abliterated UD-IQ4_XS** GGUF (tensor transplant, Apache 2.0) with **Strata CUDA 13**. It prepares the two original GGUF shards for the text-only Qwen4 engine and writes a local server profile on port **8194** (the loop kit next door uses 8185, so both can run side by side). This build runs with **MTP speculative drafting** (`--spec 2`), the expert profile, and the **Loop adapter** (`--loop-adapter Qwen4-35B-A3B-Loop.safetensors --loop-passes 3 --loop-coda universal`), so each answer is produced by three recurrent passes over the core layers.

## Install

1. Extract the ZIP into a dedicated folder on an SSD. Use 64-bit Windows with an NVIDIA GPU and a current CUDA 13-compatible NVIDIA driver. Allow about **65 GB** for a fresh install and close other models during preparation.
2. Run **INSTALL.cmd**. The first run downloads about **30.5 GB** of model weights (20.5 GB + 11.5 GB shards), the official **Loop adapter** (147.4 MB), the Strata Qwen4 engine CUDA 13 archive (694.8 MB) and the Strata Control pack (63.7 MB). It checks SHA-256 before using each download. If a download is interrupted, run the installer again in the same folder.
3. Run **START.cmd** to start Strata. In ShaetherLm or another compatible client, set the API base to `http://127.0.0.1:8194/v1` and the model to `qwen4-35b-a3b-aether-abliterated-ud-iq4_xs`. To let ShaetherLm manage Strata, select the kit folder and the generated `qwen4-aether-abliterated-iq4_xs.json` in **Settings → Connection → Strata**. Use one start method at a time.

If you already have both original GGUF shards, open PowerShell in the extracted kit and run:

```powershell
.\INSTALL.cmd -GGUFDirectory 'D:\Models\Qwen4-Abliterated-IQ4_XS'
```

Strata reads the second shard directly from that folder. The setup also accepts `-AssetDirectory` for predownloaded Strata archives and `-Port` if 8194 is already in use.

## What this build is

- **Abliterated** (P3 tensor transplant by SC117, verified 78/834 blake2b tensors, macro KLD 0.040446 against the official UD-IQ4_XS): refusal direction removed, base quality retained.
- **Loop adapter** from the official [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) repository: the engine runs `--loop-adapter --loop-passes 3 --loop-coda universal`, so the core layers are traversed three times per answer. Requests with thinking disabled automatically fall back to the stock single pass (`loop_direct_t1`).
- **2026-12-07 MTP weights** are included in shard 1 and shard 2 is byte-identical to the official Unsloth shard 2, so the Strata MTP drafter path works out of the box.
- The installer cuts the 40-layer trunk with Strata's own `qwen4_split_gguf.py`, then packs it with `iq_pack.py --compat-bf16`, exactly like the documented Qwen4 recipe (`docs/QWEN4_35B.md` in the Strata repository).

## Reference run

The local server was observed on an **RTX 5070 Ti (16 GB VRAM), 32 GB RAM and SSD** with a **119K context window (121,856 tokens)**, KV cache int8, MTP drafting on. The same engine path and hardware class as the loop kit reached **65.7 tok/s** generation and about **21.8 GB** total system RAM in use during a long generation; the abliterated build follows the same budget. Prompt ingestion and cache reuse affect the total time to answer.

## Sources

- [SC117 Qwen4-35B-A3B abliterated UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) (pinned commit `a12118c9f9bdc8eb20f02122acd881a3762b2abe`)
- [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Unsloth Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (shard 2 source of truth)
- [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) — official Loop adapter `Qwen4-35B-A3B-Loop.safetensors`
- [Strata 0.2.29 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.29) — engine `strata-q4-lite-0.1.77-windows-x86_64-cuda-cuda13.tar.gz`, control `strata-control-0.1.78-windows-x86_64.zip`
- [Strata Qwen4 recipe](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md)
- [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.4.2) — desktop app, download 1.4.2

## SHA-256

```text
UD-IQ4_XS/Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00001-of-00002.gguf  20516282464  7cfc30e5159a67346061c2084cf4e65f068b2b0ad17c12f255903767acdf317f
UD-IQ4_XS/Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00002-of-00002.gguf  11520258240  419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4
Qwen4-35B-A3B-Loop.safetensors (strata-engine)                        147355424  072faae7c344eaa807fa19c0e6c2a1d87bec7503452f5403be75d05e2210b7f2
strata-q4-lite-0.1.77-windows-x86_64-cuda-cuda13.tar.gz              694765674  01fadbf3d2e33d00c9a1be936c80a99563525a59e82b1d6fd6141341fc52b808
strata-control-0.1.78-windows-x86_64.zip                              63667055  012ab7bbba0b38a5f1fec7d7a5bf902e6d3828bca35d6c20148a8f5cfc59ec0d
```

Source of truth: SC117 `SHA256SUMS.txt` in the model repository and the Strata v0.2.29 release assets (digests served by GitHub).