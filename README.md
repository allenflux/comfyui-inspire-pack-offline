# Inspire Pack

简体中文 · [English](README.en.md)

## 简介

在同一工作流里批量绑定图像与提示词，为不同区域应用 IP-Adapter，并缓存可复用的数据。

**主要功能**

- 为图像列表配置默认正反向提示词
- 每组图文单独输出提示词标签
- 支持分区应用 IP-Adapter 和缓存中间数据

<a name="catalog"></a>

[查看全部 101 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>给一批图片逐张配提示词</summary>

按列表顺序给每张图配一组正反向提示词，批量生成时可以通过标签追溯对应的输入。多轮比较时，还能缓存重复使用的数据。

相关节点　[Bind \[ImageList, PromptList\] (Inspire)](docs-cn/ports-03.md#node-28)

![给一批图片逐张配提示词](docs-cn/art/workflow.svg)

![Bind \[ImageList, PromptList\] (Inspire) 接线图](docs-cn/art/node-028.svg)

</details>

<details>
<summary>扩展图像批次</summary>

用 `simple` 模式把单张纯色图扩展为 `batch_size=2` 的图像批次。

示例节点　[Change Image Batch Size (Inspire)](docs-cn/ports-08.md#node-71)

![扩展图像批次](docs-cn/art/node-071.svg)

</details>

## ComfyUI 工作流

[扩展图像批次 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/051-inspire-image-batch.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-inspire-pack-offline@1.23.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Bind [ImageList, PromptList] (Inspire)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-inspire-pack-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Inspire-Pack](https://github.com/ltdrdata/ComfyUI-Inspire-Pack) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`17` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
