# ComfyUI-WanAnimatePreprocess · 接线图册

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

```mermaid
flowchart LR
    N["Draw ViT Pose"]
    A["pose_data · POSEDATA<br/>width · INT<br/>height · INT<br/>retarget_padding · INT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["pose_images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["ONNX Detection Model Loader"]
    A["vitpose_model · COMBO<br/>yolo_model · COMBO<br/>onnx_device · COMBO"] -->|必填| N
    N -->|输出| Z["model · POSEMODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vitpose_model` | `COMBO` | 下拉选项 |
| 必填 | `yolo_model` | `COMBO` | 下拉选项 |
| 必填 | `onnx_device` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `POSEMODEL` | — |

<a name="node-3"></a>

### Pose and Face Detection

工作流标识 `PoseAndFaceDetection`　·　菜单 `WanAnimatePreprocess`

```mermaid
flowchart LR
    N["Pose and Face Detection"]
    A["model · POSEMODEL<br/>images · IMAGE<br/>width · INT<br/>height · INT"] -->|必填| N
    B["retarget_image · IMAGE<br/>face_padding · INT"] -->|可选| N
    N -->|输出| Z["pose_data · POSEDATA<br/>face_images · IMAGE<br/>key_frame_body_points · STRING<br/>bboxes · BBOX<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Pose Detection OneToAll Animation"]
    A["model · POSEMODEL<br/>images · IMAGE<br/>width · INT<br/>height · INT<br/>另有 3 项"] -->|必填| N
    B["ref_image · IMAGE"] -->|可选| N
    N -->|输出| Z["pose_images · IMAGE<br/>ref_pose_image · IMAGE<br/>ref_image · IMAGE<br/>ref_mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Pose Retarget Prompt Helper"]
    A["pose_data · POSEDATA"] -->|必填| N
    N -->|输出| Z["prompt · STRING<br/>retarget_prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `retarget_prompt` | `STRING` | 文本 |

[返回节点索引](../readme.md#catalog)
