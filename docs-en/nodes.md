# WanAnimatePreprocess · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### WanAnimatePreprocess

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Draw ViT Pose](ports-01.md#node-1) | `DrawViTPose` | 7 / 0 | `IMAGE` |
| [ONNX Detection Model Loader](ports-01.md#node-2) | `OnnxDetectionModelLoader` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection](ports-01.md#node-3) | `PoseAndFaceDetection` | 4 / 2 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Pose Detection OneToAll Animation](ports-01.md#node-4) | `PoseDetectionOneToAllAnimation` | 7 / 1 | `IMAGE` · `MASK` |
| [Pose Retarget Prompt Helper](ports-01.md#node-5) | `PoseRetargetPromptHelper` | 1 / 0 | `STRING` |
