# WanAnimatePreprocess

[简体中文](readme.md) · English

## About

Extract pose and face data from a driving video and render ViTPose skeletons as motion guides for Wan animation.

**Features**

- Pose keypoints, face tracks and bounding boxes
- Independent line widths for body and hand joints
- Optional rendering of head keypoints

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Extract pose skeletons from video</summary>

Nodes · [ONNX Detection Model Loader](docs-en/ports-01.md#node-2) · [Pose and Face Detection](docs-en/ports-01.md#node-3) · [Draw ViT Pose](docs-en/ports-01.md#node-1)

![Extract pose skeletons from video (Chinese diagram)](docs-cn/art/workflow.svg)

![ONNX Detection Model Loader wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Extract faces and pose skeletons from a driving video</summary>

![Extract faces and pose skeletons from a driving video](example.png)

</details>

## ComfyUI workflow

Start with [ONNX Detection Model Loader](docs-en/ports-01.md#node-2).

1. Read the driving video frames.
2. Load the pose detector.
3. Extract body keypoints.
4. Render skeletons for motion guidance.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-wananimatepreprocess-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Pose and Face Detection`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](readme.md#original)
