<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Inspire Pack · 批量配对图像与提示词并比较生成效果"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/051-inspire-image-batch.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

在同一工作流里批量绑定图像与提示词，为不同区域应用 IP-Adapter，并缓存可复用的数据。适合对比同一组素材在多种条件下的生成效果。

## 使用示例

![准备图像列表 → 编写对应的提示词 → 按顺序绑定图文 → 批量比较生成效果](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.23.4**　·　**101** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-inspire-pack-offline@1.23.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Cache Backend Data (Inspire)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Cache Backend Data (Inspire)](docs-cn/ports-01.md#node-1) | `CacheBackendData //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data \[NumberKey\] (Inspire)](docs-cn/ports-01.md#node-2) | `CacheBackendDataNumberKey //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data List (Inspire)](docs-cn/ports-01.md#node-3) | `CacheBackendDataList //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data List \[NumberKey\] (Inspire)](docs-cn/ports-01.md#node-4) | `CacheBackendDataNumberKeyList //Inspire` | 3 / 0 | `*` |
| [Is Cached (Inspire)](docs-cn/ports-01.md#node-5) | `IsCached //Inspire` | 1 / 0 | `BOOLEAN` |
| [Remove Backend Data (Inspire)](docs-cn/ports-01.md#node-6) | `RemoveBackendData //Inspire` | 1 / 1 | `*` |
| [Remove Backend Data \[NumberKey\] (Inspire)](docs-cn/ports-01.md#node-7) | `RemoveBackendDataNumberKey //Inspire` | 1 / 1 | `*` |
| [Retrieve Backend Data (Inspire)](docs-cn/ports-01.md#node-8) | `RetrieveBackendData //Inspire` | 1 / 0 | `*` |
| [Retrieve Backend Data \[NumberKey\] (Inspire)](docs-cn/ports-01.md#node-9) | `RetrieveBackendDataNumberKey //Inspire` | 1 / 0 | `*` |
| [Shared Checkpoint Loader (Inspire)](docs-cn/ports-01.md#node-10) | `CheckpointLoaderSimpleShared //Inspire` | 2 / 1 | `MODEL` · `CLIP` · `VAE` … |
| [Shared Diffusion Model Loader (Inspire)](docs-cn/ports-02.md#node-11) | `LoadDiffusionModelShared //Inspire` | 4 / 0 | `MODEL` · `STRING` |
| [Shared Text Encoder Loader (Inspire)](docs-cn/ports-02.md#node-12) | `LoadTextEncoderShared //Inspire` | 6 / 1 | `CLIP` · `STRING` |
| [Show Cached Info (Inspire)](docs-cn/ports-02.md#node-13) | `ShowCachedInfo //Inspire` | 2 / 0 | 执行终点 |
| [Stable Cascade Checkpoint Loader (Inspire)](docs-cn/ports-02.md#node-14) | `StableCascade_CheckpointLoader //Inspire` | 5 / 0 | `MODEL` · `VAE` · `CLIP_VISION` … |
| [MediaPipeFaceMesh Detector Provider](docs-cn/ports-02.md#node-15) | `MediaPipeFaceMeshDetectorProvider //Inspire` | 9 / 0 | `BBOX_DETECTOR` · `SEGM_DETECTOR` |
| [Drop Items (Inspire)](docs-cn/ports-02.md#node-16) | `DropItems //Inspire` | 1 / 0 | `*` |
| [Float Range (Inspire)](docs-cn/ports-02.md#node-17) | `FloatRange //Inspire` | 5 / 0 | `FLOAT` |
| [Foreach List◀ (Inspire)](docs-cn/ports-02.md#node-18) | `ForeachListEnd //Inspire` | 3 / 0 | `*` |
| [Worklist To Item List (Inspire)](docs-cn/ports-02.md#node-19) | `WorklistToItemList //Inspire` | 1 / 0 | `ITEM_LIST` |
| [▶Foreach List (Inspire)](docs-cn/ports-02.md#node-20) | `ForeachListBegin //Inspire` | 1 / 1 | `FOREACH_LIST_CONTROL` · `ITEM_LIST` · `*` |
| [Apply LoRA Block Weight](docs-cn/ports-03.md#node-21) | `ApplyLBW //Inspire` | 5 / 0 | `MODEL` · `CLIP` |
| [Load LoRA Block Weight](docs-cn/ports-03.md#node-22) | `LoadLBW //Inspire` | 1 / 0 | `LBW_MODEL` |
| [LoRA Block Info](docs-cn/ports-03.md#node-23) | `LoraBlockInfo //Inspire` | 4 / 0 | 执行终点 |
| [LoRA Loader (Block Weight)](docs-cn/ports-03.md#node-24) | `LoraLoaderBlockWeight //Inspire` | 13 / 0 | `MODEL` · `CLIP` · `STRING` |
| [Make LoRA Block Weight](docs-cn/ports-03.md#node-25) | `MakeLBW //Inspire` | 11 / 0 | `LBW_MODEL` · `STRING` |
| [Save LoRA Block Weight](docs-cn/ports-03.md#node-26) | `SaveLBW //Inspire` | 2 / 0 | 执行终点 |
| [XY Input: LoRA Block Weight](docs-cn/ports-03.md#node-27) | `XY Input: Lora Block Weight //Inspire` | 14 / 0 | `XY` |
| [Bind \[ImageList, PromptList\] (Inspire)](docs-cn/ports-03.md#node-28) | `BindImageListPromptList //Inspire` | 4 / 0 | `IMAGE` · `STRING` |
| [Composite Noise (Inspire)](docs-cn/ports-03.md#node-29) | `CompositeNoise //Inspire` | 5 / 0 | `NOISE_IMAGE` |
| [Global Sampler (Inspire)](docs-cn/ports-03.md#node-30) | `GlobalSampler //Inspire` | 2 / 0 | 执行终点 |
| [Global Seed (Inspire)](docs-cn/ports-04.md#node-31) | `GlobalSeed //Inspire` | 4 / 0 | 执行终点 |
| [Load Prompts From Dir (Inspire)](docs-cn/ports-04.md#node-32) | `LoadPromptsFromDir //Inspire` | 1 / 3 | `ZIPPED_PROMPT` · `INT` |
| [Load Prompts From File (Inspire)](docs-cn/ports-04.md#node-33) | `LoadPromptsFromFile //Inspire` | 1 / 4 | `ZIPPED_PROMPT` · `INT` |
| [Load Single Prompt From File (Inspire)](docs-cn/ports-04.md#node-34) | `LoadSinglePromptFromFile //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |
| [Make Basic Pipe (Inspire)](docs-cn/ports-04.md#node-35) | `MakeBasicPipe //Inspire` | 14 / 1 | `BASIC_PIPE` · `STRING` |
| [Prompt Builder (Inspire)](docs-cn/ports-04.md#node-36) | `PromptBuilder //Inspire` | 3 / 0 | `STRING` |
| [Prompt Extractor (Inspire)](docs-cn/ports-04.md#node-37) | `PromptExtractor //Inspire` | 4 / 0 | `STRING` |
| [Seed Explorer (Inspire)](docs-cn/ports-04.md#node-38) | `SeedExplorer //Inspire` | 7 / 2 | `NOISE_IMAGE` |
| [Seed Logger (Inspire)](docs-cn/ports-04.md#node-39) | `SeedLogger //Inspire` | 3 / 0 | 执行终点 |
| [Unzip Prompt (Inspire)](docs-cn/ports-04.md#node-40) | `UnzipPrompt //Inspire` | 1 / 0 | `STRING` |
| [Wildcard Encode (Inspire)](docs-cn/ports-05.md#node-41) | `WildcardEncode //Inspire` | 10 / 0 | `MODEL` · `CLIP` · `CONDITIONING` … |
| [Zip Prompt (Inspire)](docs-cn/ports-05.md#node-42) | `ZipPrompt //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |
| [Apply Regional IPAdapters (Inspire)](docs-cn/ports-05.md#node-43) | `ApplyRegionalIPAdapters //Inspire` | 2 / 0 | `MODEL` |
| [Color Mask To Depth Mask (Inspire)](docs-cn/ports-05.md#node-44) | `ColorMaskToDepthMask //Inspire` | 5 / 0 | `MASK` |
| [Regional CFG (Inspire)](docs-cn/ports-05.md#node-45) | `RegionalCFG //Inspire` | 2 / 0 | `MODEL` |
| [Regional Conditioning By Color Mask (Inspire)](docs-cn/ports-05.md#node-46) | `RegionalConditioningColorMask //Inspire` | 6 / 1 | `CONDITIONING` · `MASK` |
| [Regional Conditioning Simple (Inspire)](docs-cn/ports-05.md#node-47) | `RegionalConditioningSimple //Inspire` | 5 / 0 | `CONDITIONING` |
| [Regional IPAdapter By Color Mask (Inspire)](docs-cn/ports-05.md#node-48) | `RegionalIPAdapterColorMask //Inspire` | 9 / 4 | `REGIONAL_IPADAPTER` · `MASK` |
| [Regional IPAdapter Encoded By Color Mask (Inspire)](docs-cn/ports-05.md#node-49) | `RegionalIPAdapterEncodedColorMask //Inspire` | 8 / 1 | `REGIONAL_IPADAPTER` · `MASK` |
| [Regional IPAdapter Encoded Mask (Inspire)](docs-cn/ports-05.md#node-50) | `RegionalIPAdapterEncodedMask //Inspire` | 7 / 1 | `REGIONAL_IPADAPTER` |
| [Regional IPAdapter Mask (Inspire)](docs-cn/ports-06.md#node-51) | `RegionalIPAdapterMask //Inspire` | 8 / 4 | `REGIONAL_IPADAPTER` |
| [Regional Prompt By Color Mask (Inspire)](docs-cn/ports-06.md#node-52) | `RegionalPromptColorMask //Inspire` | 9 / 4 | `REGIONAL_PROMPTS` · `MASK` |
| [Regional Prompt Simple (Inspire)](docs-cn/ports-06.md#node-53) | `RegionalPromptSimple //Inspire` | 8 / 4 | `REGIONAL_PROMPTS` |
| [Regional Seed Explorer By Color Mask (Inspire)](docs-cn/ports-06.md#node-54) | `RegionalSeedExplorerColorMask //Inspire` | 8 / 1 | `NOISE_IMAGE` · `MASK` |
| [Regional Seed Explorer By Mask (Inspire)](docs-cn/ports-06.md#node-55) | `RegionalSeedExplorerMask //Inspire` | 7 / 1 | `NOISE_IMAGE` |
| [AnimeLineArt Preprocessor Provider (SEGS)](docs-cn/ports-06.md#node-56) | `AnimeLineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [Canny Preprocessor Provider (SEGS)](docs-cn/ports-06.md#node-57) | `Canny_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [Color Preprocessor Provider (SEGS)](docs-cn/ports-06.md#node-58) | `Color_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [DWPreprocessor Provider (SEGS)](docs-cn/ports-06.md#node-59) | `DWPreprocessor_Provider_for_SEGS //Inspire` | 6 / 0 | `SEGS_PREPROCESSOR` |
| [Fake Scribble Preprocessor Provider (SEGS)](docs-cn/ports-06.md#node-60) | `FakeScribblePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [HED Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-61) | `HEDPreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Inpaint Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-62) | `InpaintPreprocessor_Provider_for_SEGS //Inspire` | 0 / 1 | `SEGS_PREPROCESSOR` |
| [LeReS Depth Map Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-63) | `LeRes_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 1 | `SEGS_PREPROCESSOR` |
| [LineArt Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-64) | `LineArt_Preprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Manga2Anime LineArt Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-65) | `Manga2Anime_LineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [MediaPipe FaceMesh Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-66) | `MediaPipe_FaceMesh_Preprocessor_Provider_for_SEGS //Inspire` | 3 / 0 | `SEGS_PREPROCESSOR` |
| [MeshGraphormer Depth Map Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-67) | `MeshGraphormerDepthMapPreprocessorProvider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [MiDaS Depth Map Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-68) | `MiDaS_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [OpenPose Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-69) | `OpenPose_Preprocessor_Provider_for_SEGS //Inspire` | 4 / 0 | `SEGS_PREPROCESSOR` |
| [Tile Preprocessor Provider (SEGS)](docs-cn/ports-07.md#node-70) | `TilePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Change Image Batch Size (Inspire)](docs-cn/ports-08.md#node-71) | `ChangeImageBatchSize //Inspire` | 3 / 0 | `IMAGE` |
| [Change Latent Batch Size (Inspire)](docs-cn/ports-08.md#node-72) | `ChangeLatentBatchSize //Inspire` | 3 / 0 | `LATENT` |
| [CLIPTextEncodeWithWeight (Inspire)](docs-cn/ports-08.md#node-73) | `CLIPTextEncodeWithWeight //Inspire` | 4 / 0 | `CONDITIONING` |
| [Color Map To Masks (Inspire)](docs-cn/ports-08.md#node-74) | `ColorMapToMasks //Inspire` | 3 / 0 | `MASK` |
| [FromIPAdapterPipe (Inspire)](docs-cn/ports-08.md#node-75) | `FromIPAdapterPipe //Inspire` | 1 / 0 | `IPADAPTER` · `MODEL` · `CLIP_VISION` … |
| [Image Batch Splitter (Inspire)](docs-cn/ports-08.md#node-76) | `ImageBatchSplitter //Inspire` | 2 / 0 | `IMAGE` |
| [Latent Batch Splitter (Inspire)](docs-cn/ports-08.md#node-77) | `LatentBatchSplitter //Inspire` | 2 / 0 | `LATENT` |
| [List Counter (Inspire)](docs-cn/ports-08.md#node-78) | `ListCounter //Inspire` | 2 / 0 | `INT` |
| [Random Generator for List (Inspire)](docs-cn/ports-08.md#node-79) | `RandomGeneratorForList //Inspire` | 2 / 0 | `*` · `INT` |
| [Remove ControlNet (Inspire)](docs-cn/ports-08.md#node-80) | `RemoveControlNet //Inspire` | 1 / 0 | `CONDITIONING` |
| [Remove ControlNet \[RegionalPrompts\] (Inspire)](docs-cn/ports-09.md#node-81) | `RemoveControlNetFromRegionalPrompts //Inspire` | 1 / 0 | `REGIONAL_PROMPTS` |
| [RGB Hex To HSV (Inspire)](docs-cn/ports-09.md#node-82) | `RGB_HexToHSV //Inspire` | 1 / 0 | `FLOAT` |
| [Select Nth Mask (Inspire)](docs-cn/ports-09.md#node-83) | `SelectNthMask //Inspire` | 2 / 0 | `MASK` |
| [ToIPAdapterPipe (Inspire)](docs-cn/ports-09.md#node-84) | `ToIPAdapterPipe //Inspire` | 2 / 2 | `IPADAPTER_PIPE` |
| [Concat Conditionings with Multiplier (Inspire)](docs-cn/ports-09.md#node-85) | `ConcatConditioningsWithMultiplier //Inspire` | 1 / 1 | `CONDITIONING` |
| [HyperTile (Inspire)](docs-cn/ports-09.md#node-86) | `HyperTile //Inspire` | 6 / 0 | `MODEL` |
| [KSampler (inspire)](docs-cn/ports-09.md#node-87) | `KSampler //Inspire` | 14 / 3 | `LATENT` |
| [KSampler \[pipe\] (inspire)](docs-cn/ports-09.md#node-88) | `KSamplerPipe //Inspire` | 12 / 2 | `LATENT` · `VAE` |
| [KSamplerAdvanced (inspire)](docs-cn/ports-09.md#node-89) | `KSamplerAdvanced //Inspire` | 17 / 4 | `LATENT` |
| [KSamplerAdvanced \[pipe\] (inspire)](docs-cn/ports-09.md#node-90) | `KSamplerAdvancedPipe //Inspire` | 15 / 3 | `LATENT` · `VAE` |
| [RandomNoise (inspire)](docs-cn/ports-10.md#node-91) | `RandomNoise //Inspire` | 5 / 2 | `NOISE` |
| [KSampler Advanced Progress (Inspire)](docs-cn/ports-10.md#node-92) | `KSamplerAdvancedProgress //Inspire` | 17 / 2 | `LATENT` |
| [KSampler Progress (Inspire)](docs-cn/ports-10.md#node-93) | `KSamplerProgress //Inspire` | 14 / 1 | `LATENT` |
| [Conditioning Stretch (Inspire)](docs-cn/ports-10.md#node-94) | `ConditioningStretch //Inspire` | 5 / 0 | `CONDITIONING` |
| [Conditioning Upscale (Inspire)](docs-cn/ports-10.md#node-95) | `ConditioningUpscale //Inspire` | 2 / 0 | `CONDITIONING` |
| [Load Image (Inspire)](docs-cn/ports-10.md#node-96) | `LoadImage //Inspire` | 2 / 0 | `IMAGE` · `MASK` |
| [IPAdapter Model Helper (Inspire)](docs-cn/ports-10.md#node-97) | `IPAdapterModelHelper //Inspire` | 6 / 2 | `IPADAPTER_PIPE` · `IPADAPTER` · `CLIP_VISION` … |
| [Load Image Batch From Dir (Inspire)](docs-cn/ports-10.md#node-98) | `LoadImagesFromDir //Inspire` | 1 / 4 | `IMAGE` · `MASK` · `INT` |
| [Load Image List From Dir (Inspire)](docs-cn/ports-10.md#node-99) | `LoadImageListFromDir //Inspire` | 1 / 4 | `IMAGE` · `MASK` · `STRING` |
| [Scheduled CFGGuider (Inspire)](docs-cn/ports-10.md#node-100) | `ScheduledCFGGuider //Inspire` | 7 / 0 | `GUIDER` · `SIGMAS` |
| [Scheduled PerpNeg CFGGuider (Inspire)](docs-cn/ports-11.md#node-101) | `ScheduledPerpNegCFGGuider //Inspire` | 9 / 0 | `GUIDER` · `SIGMAS` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
