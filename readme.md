# WanAnimatePreprocess

简体中文 · [English](README.en.md)

## 简介

从驱动视频提取人体姿态和面部信息，绘制 ViTPose 骨架图，为 Wan 角色动画准备动作条件。

**主要功能**

- 提取姿态关键点、人脸轨迹和边界框
- 分别调整身体与手部骨架线宽
- 可选择是否绘制头部关键点

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>从驱动视频提取动作骨架</summary>

相关节点　[ONNX Detection Model Loader](docs-cn/ports-01.md#node-2) · [Pose and Face Detection](docs-cn/ports-01.md#node-3) · [Draw ViT Pose](docs-cn/ports-01.md#node-1)

![从驱动视频提取动作骨架](docs-cn/art/workflow.svg)

![ONNX Detection Model Loader 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>从驱动视频提取人脸和姿态骨架</summary>

![从驱动视频提取人脸和姿态骨架](example.png)

</details>

## ComfyUI 工作流

在画布上添加 [ONNX Detection Model Loader](docs-cn/ports-01.md#node-2)。

从驱动视频逐帧提取人体关键点与面部信息，绘制骨架图作为动作参考。生成动画前先回放骨架序列，查看手部动作和头部方向是否准确。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-wananimatepreprocess-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Pose and Face Detection`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
