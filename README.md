# Wan Start End Frames Native

简体中文 · [English](README.en.md)

## 简介

为原生 Wan 图生视频流程提供起始帧与结束帧约束。

**主要功能**

- 用起始图和结束图约束视频首尾画面
- 按 `start_percent` 和 `end_percent` 截取批次中的连续帧
- 通过 `skip_end_frames` 去掉片尾的重复帧

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>用首尾画面约束视频过渡</summary>

用两张关键画面约束片段的起点和终点，再指定生成长度。拼接连续片段时，如果前一段的尾帧与下一段的首帧相同，可跳过重复画面。

相关节点　[WanImageToVideo (Flow2)](#node-3)

![用首尾画面约束视频过渡](docs-cn/art/workflow.svg)

![WanImageToVideo (Flow2) 接线图](docs-cn/art/node-003.svg)

</details>

<details>
<summary>按比例截取帧序列</summary>

从四帧序列中截取 `25%` 至 `50%` 的区间。

示例节点　[Get Images From Batch Ranged](#node-1)

![按比例截取帧序列](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

[按比例截取帧序列 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/111-frame-slice.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-wanstartendframesnative-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `WanImageToVideo (Flow2)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Get Images From Batch Ranged</summary>

工作流标识 `GetImagesFromBatchRanged_F2`　·　菜单 `Flow2/Wan 2.1`

![Get Images From Batch Ranged · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>Wan Skip End Frame Images</summary>

工作流标识 `WanSkipEndFrameImages_F2`　·　菜单 `Flow2/Wan 2.1`

![Wan Skip End Frame Images · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `skip_end_frames` | `INT` | 0 ～ 1000 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

</details>

<a name="node-3"></a>

<details>
<summary>WanImageToVideo (Flow2)</summary>

工作流标识 `WanImageToVideo_F2`　·　菜单 `Flow2/Wan 2.1`

![WanImageToVideo (Flow2) · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 320 ～ 16384 |
| 必填 | `height` | `INT` | 320 ～ 16384 |
| 必填 | `length` | `INT` | 1 ～ 1000 |
| 必填 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 可选 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-wanstartendframesnative-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-WanStartEndFramesNative](https://github.com/Flow-two/ComfyUI-WanStartEndFramesNative) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`10` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
