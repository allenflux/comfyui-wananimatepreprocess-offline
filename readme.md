# WanAnimatePreprocess

从驱动视频提取人体姿态和面部信息，绘制 ViTPose 骨架图，为 Wan 角色动画准备动作条件。姿态重定向工具可辅助调整参考角色与源动作的对应关系。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入驱动视频帧"] --> B["加载姿态检测模型"] --> C["提取人体关键点"] --> D["绘制骨架作为动作参考"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.6**　·　**5** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-wananimatepreprocess-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Draw ViT Pose**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Draw ViT Pose](docs-cn/ports-01.md#node-1) | `DrawViTPose` | 7 / 0 | `IMAGE` |
| [ONNX Detection Model Loader](docs-cn/ports-01.md#node-2) | `OnnxDetectionModelLoader` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection](docs-cn/ports-01.md#node-3) | `PoseAndFaceDetection` | 4 / 2 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Pose Detection OneToAll Animation](docs-cn/ports-01.md#node-4) | `PoseDetectionOneToAllAnimation` | 7 / 1 | `IMAGE` · `MASK` |
| [Pose Retarget Prompt Helper](docs-cn/ports-01.md#node-5) | `PoseRetargetPromptHelper` | 1 / 0 | `STRING` |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-wananimatepreprocess-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-WanAnimatePreprocess](https://github.com/kijai/ComfyUI-WanAnimatePreprocess.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
