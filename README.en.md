# Wan Start End Frames Native

[简体中文](README.md) · English

## About

Guide native Wan video generation with first and last frames. Select frame ranges and trim repeated endpoints when joining clips.

**Features**

- Start and end image conditioning for Wan video
- Frame range selection by percentage of the batch
- Trailing frame removal with `skip_end_frames`

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Guide a transition with endpoint frames</summary>

1. Choose the first and last frames.
2. Set the transition length.
3. Encode both frame conditions.
4. Sample and decode the transition.

Nodes · [WanImageToVideo (Flow2)](#node-3)

![Guide a transition with endpoint frames (Chinese diagram)](docs-cn/art/workflow.svg)

![WanImageToVideo (Flow2) wiring diagram](docs-cn/art/node-003.svg)

</details>

<details>
<summary>Slice a frame batch by percentage</summary>

Select the interval from `25%` to `50%` of a four-frame sequence.

Example node · [Get Images From Batch Ranged](#node-1)

![Slice a frame batch by percentage](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

[Slice a frame batch by percentage · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/111-frame-slice.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-wanstartendframesnative-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `WanImageToVideo (Flow2)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Get Images From Batch Ranged</summary>

Workflow ID `GetImagesFromBatchRanged_F2` · Menu `Flow2/Wan 2.1`

![Get Images From Batch Ranged · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>Wan Skip End Frame Images</summary>

Workflow ID `WanSkipEndFrameImages_F2` · Menu `Flow2/Wan 2.1`

![Wan Skip End Frame Images · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `skip_end_frames` | `INT` | 0 to 1000 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

</details>

<a name="node-3"></a>

<details>
<summary>WanImageToVideo (Flow2)</summary>

Workflow ID `WanImageToVideo_F2` · Menu `Flow2/Wan 2.1`

![WanImageToVideo (Flow2) · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 320 to 16384 |
| Required | `height` | `INT` | 320 to 16384 |
| Required | `length` | `INT` | 1 to 1000 |
| Required | `start_image` | `IMAGE` | Image batch |
| Optional | `end_image` | `IMAGE` | Image batch |
| Optional | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
