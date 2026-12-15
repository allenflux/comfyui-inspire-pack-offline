# Inspire Pack · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [InspirePack/Backend](#group-1) (14)
- [InspirePack/Detector](#group-2) (1)
- [InspirePack/List](#group-3) (5)
- [InspirePack/LoraBlockWeight](#group-4) (7)
- [InspirePack/Prompt](#group-5) (15)
- [InspirePack/Regional](#group-6) (13)
- [InspirePack/SEGS/ControlNet](#group-7) (15)
- [InspirePack/Util](#group-8) (14)
- [InspirePack/__for_testing](#group-9) (2)
- [InspirePack/a1111_compat](#group-10) (5)
- [InspirePack/analysis](#group-11) (2)
- [InspirePack/conditioning](#group-12) (2)
- [InspirePack/image](#group-13) (1)
- [InspirePack/models](#group-14) (1)
- [image](#group-15) (2)
- [sampling/custom_sampling/guiders](#group-16) (2)

</details>

<a name="group-1"></a>

### InspirePack/Backend

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Cache Backend Data (Inspire)](ports-01.md#node-1) | `CacheBackendData //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data \[NumberKey\] (Inspire)](ports-01.md#node-2) | `CacheBackendDataNumberKey //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data List (Inspire)](ports-01.md#node-3) | `CacheBackendDataList //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data List \[NumberKey\] (Inspire)](ports-01.md#node-4) | `CacheBackendDataNumberKeyList //Inspire` | 3 / 0 | `*` |
| [Is Cached (Inspire)](ports-01.md#node-5) | `IsCached //Inspire` | 1 / 0 | `BOOLEAN` |
| [Remove Backend Data (Inspire)](ports-01.md#node-6) | `RemoveBackendData //Inspire` | 1 / 1 | `*` |
| [Remove Backend Data \[NumberKey\] (Inspire)](ports-01.md#node-7) | `RemoveBackendDataNumberKey //Inspire` | 1 / 1 | `*` |
| [Retrieve Backend Data (Inspire)](ports-01.md#node-8) | `RetrieveBackendData //Inspire` | 1 / 0 | `*` |
| [Retrieve Backend Data \[NumberKey\] (Inspire)](ports-01.md#node-9) | `RetrieveBackendDataNumberKey //Inspire` | 1 / 0 | `*` |
| [Shared Checkpoint Loader (Inspire)](ports-01.md#node-10) | `CheckpointLoaderSimpleShared //Inspire` | 2 / 1 | `MODEL` · `CLIP` · `VAE` … |
| [Shared Diffusion Model Loader (Inspire)](ports-02.md#node-11) | `LoadDiffusionModelShared //Inspire` | 4 / 0 | `MODEL` · `STRING` |
| [Shared Text Encoder Loader (Inspire)](ports-02.md#node-12) | `LoadTextEncoderShared //Inspire` | 6 / 1 | `CLIP` · `STRING` |
| [Show Cached Info (Inspire)](ports-02.md#node-13) | `ShowCachedInfo //Inspire` | 2 / 0 | Output node |
| [Stable Cascade Checkpoint Loader (Inspire)](ports-02.md#node-14) | `StableCascade_CheckpointLoader //Inspire` | 5 / 0 | `MODEL` · `VAE` · `CLIP_VISION` … |

<a name="group-2"></a>

### InspirePack/Detector

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MediaPipeFaceMesh Detector Provider](ports-02.md#node-15) | `MediaPipeFaceMeshDetectorProvider //Inspire` | 9 / 0 | `BBOX_DETECTOR` · `SEGM_DETECTOR` |

<a name="group-3"></a>

### InspirePack/List

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Drop Items (Inspire)](ports-02.md#node-16) | `DropItems //Inspire` | 1 / 0 | `*` |
| [Float Range (Inspire)](ports-02.md#node-17) | `FloatRange //Inspire` | 5 / 0 | `FLOAT` |
| [Foreach List◀ (Inspire)](ports-02.md#node-18) | `ForeachListEnd //Inspire` | 3 / 0 | `*` |
| [Worklist To Item List (Inspire)](ports-02.md#node-19) | `WorklistToItemList //Inspire` | 1 / 0 | `ITEM_LIST` |
| [▶Foreach List (Inspire)](ports-02.md#node-20) | `ForeachListBegin //Inspire` | 1 / 1 | `FOREACH_LIST_CONTROL` · `ITEM_LIST` · `*` |

<a name="group-4"></a>

### InspirePack/LoraBlockWeight

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply LoRA Block Weight](ports-03.md#node-21) | `ApplyLBW //Inspire` | 5 / 0 | `MODEL` · `CLIP` |
| [Load LoRA Block Weight](ports-03.md#node-22) | `LoadLBW //Inspire` | 1 / 0 | `LBW_MODEL` |
| [LoRA Block Info](ports-03.md#node-23) | `LoraBlockInfo //Inspire` | 4 / 0 | Output node |
| [LoRA Loader (Block Weight)](ports-03.md#node-24) | `LoraLoaderBlockWeight //Inspire` | 13 / 0 | `MODEL` · `CLIP` · `STRING` |
| [Make LoRA Block Weight](ports-03.md#node-25) | `MakeLBW //Inspire` | 11 / 0 | `LBW_MODEL` · `STRING` |
| [Save LoRA Block Weight](ports-03.md#node-26) | `SaveLBW //Inspire` | 2 / 0 | Output node |
| [XY Input: LoRA Block Weight](ports-03.md#node-27) | `XY Input: Lora Block Weight //Inspire` | 14 / 0 | `XY` |

<a name="group-5"></a>

### InspirePack/Prompt

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Bind \[ImageList, PromptList\] (Inspire)](ports-03.md#node-28) | `BindImageListPromptList //Inspire` | 4 / 0 | `IMAGE` · `STRING` |
| [Composite Noise (Inspire)](ports-03.md#node-29) | `CompositeNoise //Inspire` | 5 / 0 | `NOISE_IMAGE` |
| [Global Sampler (Inspire)](ports-03.md#node-30) | `GlobalSampler //Inspire` | 2 / 0 | Output node |
| [Global Seed (Inspire)](ports-04.md#node-31) | `GlobalSeed //Inspire` | 4 / 0 | Output node |
| [Load Prompts From Dir (Inspire)](ports-04.md#node-32) | `LoadPromptsFromDir //Inspire` | 1 / 3 | `ZIPPED_PROMPT` · `INT` |
| [Load Prompts From File (Inspire)](ports-04.md#node-33) | `LoadPromptsFromFile //Inspire` | 1 / 4 | `ZIPPED_PROMPT` · `INT` |
| [Load Single Prompt From File (Inspire)](ports-04.md#node-34) | `LoadSinglePromptFromFile //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |
| [Make Basic Pipe (Inspire)](ports-04.md#node-35) | `MakeBasicPipe //Inspire` | 14 / 1 | `BASIC_PIPE` · `STRING` |
| [Prompt Builder (Inspire)](ports-04.md#node-36) | `PromptBuilder //Inspire` | 3 / 0 | `STRING` |
| [Prompt Extractor (Inspire)](ports-04.md#node-37) | `PromptExtractor //Inspire` | 4 / 0 | `STRING` |
| [Seed Explorer (Inspire)](ports-04.md#node-38) | `SeedExplorer //Inspire` | 7 / 2 | `NOISE_IMAGE` |
| [Seed Logger (Inspire)](ports-04.md#node-39) | `SeedLogger //Inspire` | 3 / 0 | Output node |
| [Unzip Prompt (Inspire)](ports-04.md#node-40) | `UnzipPrompt //Inspire` | 1 / 0 | `STRING` |
| [Wildcard Encode (Inspire)](ports-05.md#node-41) | `WildcardEncode //Inspire` | 10 / 0 | `MODEL` · `CLIP` · `CONDITIONING` … |
| [Zip Prompt (Inspire)](ports-05.md#node-42) | `ZipPrompt //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |

<a name="group-6"></a>

### InspirePack/Regional

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Regional IPAdapters (Inspire)](ports-05.md#node-43) | `ApplyRegionalIPAdapters //Inspire` | 2 / 0 | `MODEL` |
| [Color Mask To Depth Mask (Inspire)](ports-05.md#node-44) | `ColorMaskToDepthMask //Inspire` | 5 / 0 | `MASK` |
| [Regional CFG (Inspire)](ports-05.md#node-45) | `RegionalCFG //Inspire` | 2 / 0 | `MODEL` |
| [Regional Conditioning By Color Mask (Inspire)](ports-05.md#node-46) | `RegionalConditioningColorMask //Inspire` | 6 / 1 | `CONDITIONING` · `MASK` |
| [Regional Conditioning Simple (Inspire)](ports-05.md#node-47) | `RegionalConditioningSimple //Inspire` | 5 / 0 | `CONDITIONING` |
| [Regional IPAdapter By Color Mask (Inspire)](ports-05.md#node-48) | `RegionalIPAdapterColorMask //Inspire` | 9 / 4 | `REGIONAL_IPADAPTER` · `MASK` |
| [Regional IPAdapter Encoded By Color Mask (Inspire)](ports-05.md#node-49) | `RegionalIPAdapterEncodedColorMask //Inspire` | 8 / 1 | `REGIONAL_IPADAPTER` · `MASK` |
| [Regional IPAdapter Encoded Mask (Inspire)](ports-05.md#node-50) | `RegionalIPAdapterEncodedMask //Inspire` | 7 / 1 | `REGIONAL_IPADAPTER` |
| [Regional IPAdapter Mask (Inspire)](ports-06.md#node-51) | `RegionalIPAdapterMask //Inspire` | 8 / 4 | `REGIONAL_IPADAPTER` |
| [Regional Prompt By Color Mask (Inspire)](ports-06.md#node-52) | `RegionalPromptColorMask //Inspire` | 9 / 4 | `REGIONAL_PROMPTS` · `MASK` |
| [Regional Prompt Simple (Inspire)](ports-06.md#node-53) | `RegionalPromptSimple //Inspire` | 8 / 4 | `REGIONAL_PROMPTS` |
| [Regional Seed Explorer By Color Mask (Inspire)](ports-06.md#node-54) | `RegionalSeedExplorerColorMask //Inspire` | 8 / 1 | `NOISE_IMAGE` · `MASK` |
| [Regional Seed Explorer By Mask (Inspire)](ports-06.md#node-55) | `RegionalSeedExplorerMask //Inspire` | 7 / 1 | `NOISE_IMAGE` |

<a name="group-7"></a>

### InspirePack/SEGS/ControlNet

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [AnimeLineArt Preprocessor Provider (SEGS)](ports-06.md#node-56) | `AnimeLineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [Canny Preprocessor Provider (SEGS)](ports-06.md#node-57) | `Canny_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [Color Preprocessor Provider (SEGS)](ports-06.md#node-58) | `Color_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [DWPreprocessor Provider (SEGS)](ports-06.md#node-59) | `DWPreprocessor_Provider_for_SEGS //Inspire` | 6 / 0 | `SEGS_PREPROCESSOR` |
| [Fake Scribble Preprocessor Provider (SEGS)](ports-06.md#node-60) | `FakeScribblePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [HED Preprocessor Provider (SEGS)](ports-07.md#node-61) | `HEDPreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Inpaint Preprocessor Provider (SEGS)](ports-07.md#node-62) | `InpaintPreprocessor_Provider_for_SEGS //Inspire` | 0 / 1 | `SEGS_PREPROCESSOR` |
| [LeReS Depth Map Preprocessor Provider (SEGS)](ports-07.md#node-63) | `LeRes_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 1 | `SEGS_PREPROCESSOR` |
| [LineArt Preprocessor Provider (SEGS)](ports-07.md#node-64) | `LineArt_Preprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Manga2Anime LineArt Preprocessor Provider (SEGS)](ports-07.md#node-65) | `Manga2Anime_LineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [MediaPipe FaceMesh Preprocessor Provider (SEGS)](ports-07.md#node-66) | `MediaPipe_FaceMesh_Preprocessor_Provider_for_SEGS //Inspire` | 3 / 0 | `SEGS_PREPROCESSOR` |
| [MeshGraphormer Depth Map Preprocessor Provider (SEGS)](ports-07.md#node-67) | `MeshGraphormerDepthMapPreprocessorProvider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [MiDaS Depth Map Preprocessor Provider (SEGS)](ports-07.md#node-68) | `MiDaS_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [OpenPose Preprocessor Provider (SEGS)](ports-07.md#node-69) | `OpenPose_Preprocessor_Provider_for_SEGS //Inspire` | 4 / 0 | `SEGS_PREPROCESSOR` |
| [Tile Preprocessor Provider (SEGS)](ports-07.md#node-70) | `TilePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |

<a name="group-8"></a>

### InspirePack/Util

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Change Image Batch Size (Inspire)](ports-08.md#node-71) | `ChangeImageBatchSize //Inspire` | 3 / 0 | `IMAGE` |
| [Change Latent Batch Size (Inspire)](ports-08.md#node-72) | `ChangeLatentBatchSize //Inspire` | 3 / 0 | `LATENT` |
| [CLIPTextEncodeWithWeight (Inspire)](ports-08.md#node-73) | `CLIPTextEncodeWithWeight //Inspire` | 4 / 0 | `CONDITIONING` |
| [Color Map To Masks (Inspire)](ports-08.md#node-74) | `ColorMapToMasks //Inspire` | 3 / 0 | `MASK` |
| [FromIPAdapterPipe (Inspire)](ports-08.md#node-75) | `FromIPAdapterPipe //Inspire` | 1 / 0 | `IPADAPTER` · `MODEL` · `CLIP_VISION` … |
| [Image Batch Splitter (Inspire)](ports-08.md#node-76) | `ImageBatchSplitter //Inspire` | 2 / 0 | `IMAGE` |
| [Latent Batch Splitter (Inspire)](ports-08.md#node-77) | `LatentBatchSplitter //Inspire` | 2 / 0 | `LATENT` |
| [List Counter (Inspire)](ports-08.md#node-78) | `ListCounter //Inspire` | 2 / 0 | `INT` |
| [Random Generator for List (Inspire)](ports-08.md#node-79) | `RandomGeneratorForList //Inspire` | 2 / 0 | `*` · `INT` |
| [Remove ControlNet (Inspire)](ports-08.md#node-80) | `RemoveControlNet //Inspire` | 1 / 0 | `CONDITIONING` |
| [Remove ControlNet \[RegionalPrompts\] (Inspire)](ports-09.md#node-81) | `RemoveControlNetFromRegionalPrompts //Inspire` | 1 / 0 | `REGIONAL_PROMPTS` |
| [RGB Hex To HSV (Inspire)](ports-09.md#node-82) | `RGB_HexToHSV //Inspire` | 1 / 0 | `FLOAT` |
| [Select Nth Mask (Inspire)](ports-09.md#node-83) | `SelectNthMask //Inspire` | 2 / 0 | `MASK` |
| [ToIPAdapterPipe (Inspire)](ports-09.md#node-84) | `ToIPAdapterPipe //Inspire` | 2 / 2 | `IPADAPTER_PIPE` |

<a name="group-9"></a>

### InspirePack/__for_testing

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Concat Conditionings with Multiplier (Inspire)](ports-09.md#node-85) | `ConcatConditioningsWithMultiplier //Inspire` | 1 / 1 | `CONDITIONING` |
| [HyperTile (Inspire)](ports-09.md#node-86) | `HyperTile //Inspire` | 6 / 0 | `MODEL` |

<a name="group-10"></a>

### InspirePack/a1111_compat

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [KSampler (inspire)](ports-09.md#node-87) | `KSampler //Inspire` | 14 / 3 | `LATENT` |
| [KSampler \[pipe\] (inspire)](ports-09.md#node-88) | `KSamplerPipe //Inspire` | 12 / 2 | `LATENT` · `VAE` |
| [KSamplerAdvanced (inspire)](ports-09.md#node-89) | `KSamplerAdvanced //Inspire` | 17 / 4 | `LATENT` |
| [KSamplerAdvanced \[pipe\] (inspire)](ports-09.md#node-90) | `KSamplerAdvancedPipe //Inspire` | 15 / 3 | `LATENT` · `VAE` |
| [RandomNoise (inspire)](ports-10.md#node-91) | `RandomNoise //Inspire` | 5 / 2 | `NOISE` |

<a name="group-11"></a>

### InspirePack/analysis

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [KSampler Advanced Progress (Inspire)](ports-10.md#node-92) | `KSamplerAdvancedProgress //Inspire` | 17 / 2 | `LATENT` |
| [KSampler Progress (Inspire)](ports-10.md#node-93) | `KSamplerProgress //Inspire` | 14 / 1 | `LATENT` |

<a name="group-12"></a>

### InspirePack/conditioning

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Conditioning Stretch (Inspire)](ports-10.md#node-94) | `ConditioningStretch //Inspire` | 5 / 0 | `CONDITIONING` |
| [Conditioning Upscale (Inspire)](ports-10.md#node-95) | `ConditioningUpscale //Inspire` | 2 / 0 | `CONDITIONING` |

<a name="group-13"></a>

### InspirePack/image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load Image (Inspire)](ports-10.md#node-96) | `LoadImage //Inspire` | 2 / 0 | `IMAGE` · `MASK` |

<a name="group-14"></a>

### InspirePack/models

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [IPAdapter Model Helper (Inspire)](ports-10.md#node-97) | `IPAdapterModelHelper //Inspire` | 6 / 2 | `IPADAPTER_PIPE` · `IPADAPTER` · `CLIP_VISION` … |

<a name="group-15"></a>

### image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load Image Batch From Dir (Inspire)](ports-10.md#node-98) | `LoadImagesFromDir //Inspire` | 1 / 4 | `IMAGE` · `MASK` · `INT` |
| [Load Image List From Dir (Inspire)](ports-10.md#node-99) | `LoadImageListFromDir //Inspire` | 1 / 4 | `IMAGE` · `MASK` · `STRING` |

<a name="group-16"></a>

### sampling/custom_sampling/guiders

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Scheduled CFGGuider (Inspire)](ports-10.md#node-100) | `ScheduledCFGGuider //Inspire` | 7 / 0 | `GUIDER` · `SIGMAS` |
| [Scheduled PerpNeg CFGGuider (Inspire)](ports-11.md#node-101) | `ScheduledPerpNegCFGGuider //Inspire` | 9 / 0 | `GUIDER` · `SIGMAS` |
