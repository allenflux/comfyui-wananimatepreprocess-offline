# WanAnimatePreprocess · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Draw ViT Pose](#node-1) | `DrawViTPose` | 7 / 0 | `IMAGE` |
| [ONNX Detection Model Loader](#node-2) | `OnnxDetectionModelLoader` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection](#node-3) | `PoseAndFaceDetection` | 4 / 2 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Pose Detection OneToAll Animation](#node-4) | `PoseDetectionOneToAllAnimation` | 7 / 1 | `IMAGE` · `MASK` |
| [Pose Retarget Prompt Helper](#node-5) | `PoseRetargetPromptHelper` | 1 / 0 | `STRING` |

<a name="node-1"></a>

### Draw ViT Pose

Workflow ID `DrawViTPose` · Menu `WanAnimatePreprocess`

![Draw ViT Pose · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Required | `retarget_padding` | `INT` | 0 to 512 |
| Required | `body_stick_width` | `INT` | -1 to 20 |
| Required | `hand_stick_width` | `INT` | -1 to 20 |
| Required | `draw_head` | `BOOLEAN` | Boolean |
| Output 1 | `pose_images` | `IMAGE` | Image batch |

<a name="node-2"></a>

### ONNX Detection Model Loader

Workflow ID `OnnxDetectionModelLoader` · Menu `WanAnimatePreprocess`

![ONNX Detection Model Loader · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vitpose_model` | `COMBO` | Dropdown |
| Required | `yolo_model` | `COMBO` | Dropdown |
| Required | `onnx_device` | `COMBO` | Dropdown |
| Output 1 | `model` | `POSEMODEL` | — |

<a name="node-3"></a>

### Pose and Face Detection

Workflow ID `PoseAndFaceDetection` · Menu `WanAnimatePreprocess`

![Pose and Face Detection · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `POSEMODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Optional | `retarget_image` | `IMAGE` | Image batch |
| Optional | `face_padding` | `INT` | 0 to 512 |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `face_images` | `IMAGE` | Image batch |
| Output 3 | `key_frame_body_points` | `STRING` | Text |
| Output 4 | `bboxes` | `BBOX` | — |
| Output 5 | `face_bboxes` | `BBOX,` | — |

<a name="node-4"></a>

### Pose Detection OneToAll Animation

Workflow ID `PoseDetectionOneToAllAnimation` · Menu `WanAnimatePreprocess`

![Pose Detection OneToAll Animation · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `POSEMODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Required | `align_to` | `COMBO` | Dropdown |
| Required | `draw_face_points` | `COMBO` | Dropdown |
| Required | `draw_head` | `COMBO` | Dropdown |
| Optional | `ref_image` | `IMAGE` | Image batch |
| Output 1 | `pose_images` | `IMAGE` | Image batch |
| Output 2 | `ref_pose_image` | `IMAGE` | Image batch |
| Output 3 | `ref_image` | `IMAGE` | Image batch |
| Output 4 | `ref_mask` | `MASK` | Mask |

<a name="node-5"></a>

### Pose Retarget Prompt Helper

Workflow ID `PoseRetargetPromptHelper` · Menu `WanAnimatePreprocess`

![Pose Retarget Prompt Helper · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Output 1 | `prompt` | `STRING` | Text |
| Output 2 | `retarget_prompt` | `STRING` | Text |

[Node index](nodes.md)
