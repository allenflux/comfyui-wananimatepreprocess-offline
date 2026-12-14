# WanAnimatePreprocess · 接线图册

[返回节点索引](../readme.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Draw ViT Pose](#node-1) | `DrawViTPose` | 7 / 0 | `IMAGE` |
| [ONNX Detection Model Loader](#node-2) | `OnnxDetectionModelLoader` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection](#node-3) | `PoseAndFaceDetection` | 4 / 2 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Pose Detection OneToAll Animation](#node-4) | `PoseDetectionOneToAllAnimation` | 7 / 1 | `IMAGE` · `MASK` |
| [Pose Retarget Prompt Helper](#node-5) | `PoseRetargetPromptHelper` | 1 / 0 | `STRING` |

<a name="node-1"></a>

### Draw ViT Pose

工作流标识 `DrawViTPose`　·　菜单 `WanAnimatePreprocess`

![Draw ViT Pose · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `retarget_padding` | `INT` | 0 ～ 512 |
| 必填 | `body_stick_width` | `INT` | -1 ～ 20 |
| 必填 | `hand_stick_width` | `INT` | -1 ～ 20 |
| 必填 | `draw_head` | `BOOLEAN` | 布尔值 |
| 输出 1 | `pose_images` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### ONNX Detection Model Loader

工作流标识 `OnnxDetectionModelLoader`　·　菜单 `WanAnimatePreprocess`

![ONNX Detection Model Loader · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vitpose_model` | `COMBO` | 下拉选项 |
| 必填 | `yolo_model` | `COMBO` | 下拉选项 |
| 必填 | `onnx_device` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `POSEMODEL` | — |

<a name="node-3"></a>

### Pose and Face Detection

工作流标识 `PoseAndFaceDetection`　·　菜单 `WanAnimatePreprocess`

![Pose and Face Detection · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `POSEMODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 可选 | `retarget_image` | `IMAGE` | 图像批次 |
| 可选 | `face_padding` | `INT` | 0 ～ 512 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `face_images` | `IMAGE` | 图像批次 |
| 输出 3 | `key_frame_body_points` | `STRING` | 文本 |
| 输出 4 | `bboxes` | `BBOX` | — |
| 输出 5 | `face_bboxes` | `BBOX,` | — |

<a name="node-4"></a>

### Pose Detection OneToAll Animation

工作流标识 `PoseDetectionOneToAllAnimation`　·　菜单 `WanAnimatePreprocess`

![Pose Detection OneToAll Animation · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `POSEMODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `align_to` | `COMBO` | 下拉选项 |
| 必填 | `draw_face_points` | `COMBO` | 下拉选项 |
| 必填 | `draw_head` | `COMBO` | 下拉选项 |
| 可选 | `ref_image` | `IMAGE` | 图像批次 |
| 输出 1 | `pose_images` | `IMAGE` | 图像批次 |
| 输出 2 | `ref_pose_image` | `IMAGE` | 图像批次 |
| 输出 3 | `ref_image` | `IMAGE` | 图像批次 |
| 输出 4 | `ref_mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Pose Retarget Prompt Helper

工作流标识 `PoseRetargetPromptHelper`　·　菜单 `WanAnimatePreprocess`

![Pose Retarget Prompt Helper · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `retarget_prompt` | `STRING` | 文本 |

[返回节点索引](../readme.md#catalog)
