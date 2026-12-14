# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Regional IPAdapter Mask (Inspire)](#node-51) | `RegionalIPAdapterMask //Inspire` | 8 / 4 | `REGIONAL_IPADAPTER` |
| [Regional Prompt By Color Mask (Inspire)](#node-52) | `RegionalPromptColorMask //Inspire` | 9 / 4 | `REGIONAL_PROMPTS` · `MASK` |
| [Regional Prompt Simple (Inspire)](#node-53) | `RegionalPromptSimple //Inspire` | 8 / 4 | `REGIONAL_PROMPTS` |
| [Regional Seed Explorer By Color Mask (Inspire)](#node-54) | `RegionalSeedExplorerColorMask //Inspire` | 8 / 1 | `NOISE_IMAGE` · `MASK` |
| [Regional Seed Explorer By Mask (Inspire)](#node-55) | `RegionalSeedExplorerMask //Inspire` | 7 / 1 | `NOISE_IMAGE` |
| [AnimeLineArt Preprocessor Provider (SEGS)](#node-56) | `AnimeLineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [Canny Preprocessor Provider (SEGS)](#node-57) | `Canny_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [Color Preprocessor Provider (SEGS)](#node-58) | `Color_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [DWPreprocessor Provider (SEGS)](#node-59) | `DWPreprocessor_Provider_for_SEGS //Inspire` | 6 / 0 | `SEGS_PREPROCESSOR` |
| [Fake Scribble Preprocessor Provider (SEGS)](#node-60) | `FakeScribblePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |

<a name="node-51"></a>

### Regional IPAdapter Mask (Inspire)

工作流标识 `RegionalIPAdapterMask //Inspire`　·　菜单 `InspirePack/Regional`

```mermaid
flowchart LR
    N["Regional IPAdapter Mask (Inspire)"]
    A["mask · MASK<br/>image · IMAGE<br/>weight · FLOAT<br/>noise · FLOAT<br/>另有 4 项"] -->|必填| N
    B["faceid_v2 · BOOLEAN<br/>weight_v2 · FLOAT<br/>combine_embeds · COMBO<br/>neg_image · IMAGE"] -->|可选| N
    N -->|输出| Z["REGIONAL_IPADAPTER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `noise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `unfold_batch` | `BOOLEAN` | 布尔值 |
| 可选 | `faceid_v2` | `BOOLEAN` | 布尔值 |
| 可选 | `weight_v2` | `FLOAT` | -1 ～ 3 |
| 可选 | `combine_embeds` | `COMBO` | 下拉选项 |
| 可选 | `neg_image` | `IMAGE` | 图像批次 |
| 输出 1 | `REGIONAL_IPADAPTER` | `REGIONAL_IPADAPTER` | — |

<a name="node-52"></a>

### Regional Prompt By Color Mask (Inspire)

工作流标识 `RegionalPromptColorMask //Inspire`　·　菜单 `InspirePack/Regional`

```mermaid
flowchart LR
    N["Regional Prompt By Color Mask (Inspire)"]
    A["basic_pipe · BASIC_PIPE<br/>color_mask · IMAGE<br/>mask_color · STRING<br/>cfg · FLOAT<br/>另有 5 项"] -->|必填| N
    B["variation_seed · INT<br/>variation_strength · FLOAT<br/>variation_method · COMBO<br/>scheduler_func_opt · SCHEDULER_FUNC"] -->|可选| N
    N -->|输出| Z["REGIONAL_PROMPTS<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `basic_pipe` | `BASIC_PIPE` | — |
| 必填 | `color_mask` | `IMAGE` | 图像批次 |
| 必填 | `mask_color` | `STRING` | 文本 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `wildcard_prompt` | `STRING` | 文本 |
| 必填 | `controlnet_in_pipe` | `BOOLEAN` | 布尔值 |
| 必填 | `sigma_factor` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `variation_seed` | `INT` | 整数 |
| 可选 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 输出 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-53"></a>

### Regional Prompt Simple (Inspire)

工作流标识 `RegionalPromptSimple //Inspire`　·　菜单 `InspirePack/Regional`

```mermaid
flowchart LR
    N["Regional Prompt Simple (Inspire)"]
    A["basic_pipe · BASIC_PIPE<br/>mask · MASK<br/>cfg · FLOAT<br/>sampler_name · COMBO<br/>另有 4 项"] -->|必填| N
    B["variation_seed · INT<br/>variation_strength · FLOAT<br/>variation_method · COMBO<br/>scheduler_func_opt · SCHEDULER_FUNC"] -->|可选| N
    N -->|输出| Z["REGIONAL_PROMPTS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `basic_pipe` | `BASIC_PIPE` | — |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `wildcard_prompt` | `STRING` | 文本 |
| 必填 | `controlnet_in_pipe` | `BOOLEAN` | 布尔值 |
| 必填 | `sigma_factor` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `variation_seed` | `INT` | 整数 |
| 可选 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 输出 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |

<a name="node-54"></a>

### Regional Seed Explorer By Color Mask (Inspire)

工作流标识 `RegionalSeedExplorerColorMask //Inspire`　·　菜单 `InspirePack/Regional`

```mermaid
flowchart LR
    N["Regional Seed Explorer By Color Mask (Inspire)"]
    A["color_mask · IMAGE<br/>mask_color · STRING<br/>noise · NOISE_IMAGE<br/>seed_prompt · STRING<br/>另有 4 项"] -->|必填| N
    B["variation_method · COMBO"] -->|可选| N
    N -->|输出| Z["NOISE_IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_mask` | `IMAGE` | 图像批次 |
| 必填 | `mask_color` | `STRING` | 文本 |
| 必填 | `noise` | `NOISE_IMAGE` | — |
| 必填 | `seed_prompt` | `STRING` | 文本 |
| 必填 | `enable_additional` | `BOOLEAN` | 布尔值 |
| 必填 | `additional_seed` | `INT` | 整数 |
| 必填 | `additional_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 输出 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-55"></a>

### Regional Seed Explorer By Mask (Inspire)

工作流标识 `RegionalSeedExplorerMask //Inspire`　·　菜单 `InspirePack/Regional`

```mermaid
flowchart LR
    N["Regional Seed Explorer By Mask (Inspire)"]
    A["mask · MASK<br/>noise · NOISE_IMAGE<br/>seed_prompt · STRING<br/>enable_additional · BOOLEAN<br/>另有 3 项"] -->|必填| N
    B["variation_method · COMBO"] -->|可选| N
    N -->|输出| Z["NOISE_IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `noise` | `NOISE_IMAGE` | — |
| 必填 | `seed_prompt` | `STRING` | 文本 |
| 必填 | `enable_additional` | `BOOLEAN` | 布尔值 |
| 必填 | `additional_seed` | `INT` | 整数 |
| 必填 | `additional_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 输出 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |

<a name="node-56"></a>

### AnimeLineArt Preprocessor Provider (SEGS)

工作流标识 `AnimeLineArt_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

```mermaid
flowchart LR
    N["AnimeLineArt Preprocessor Provider (SEGS)"]
    N -->|输出| Z["SEGS_PREPROCESSOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-57"></a>

### Canny Preprocessor Provider (SEGS)

工作流标识 `Canny_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

```mermaid
flowchart LR
    N["Canny Preprocessor Provider (SEGS)"]
    A["low_threshold · FLOAT<br/>high_threshold · FLOAT"] -->|必填| N
    N -->|输出| Z["SEGS_PREPROCESSOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `low_threshold` | `FLOAT` | 0.01 ～ 0.99 |
| 必填 | `high_threshold` | `FLOAT` | 0.01 ～ 0.99 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-58"></a>

### Color Preprocessor Provider (SEGS)

工作流标识 `Color_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

```mermaid
flowchart LR
    N["Color Preprocessor Provider (SEGS)"]
    N -->|输出| Z["SEGS_PREPROCESSOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-59"></a>

### DWPreprocessor Provider (SEGS)

工作流标识 `DWPreprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

```mermaid
flowchart LR
    N["DWPreprocessor Provider (SEGS)"]
    A["detect_hand · BOOLEAN<br/>detect_body · BOOLEAN<br/>detect_face · BOOLEAN<br/>resolution_upscale_by · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["SEGS_PREPROCESSOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `detect_hand` | `BOOLEAN` | 布尔值 |
| 必填 | `detect_body` | `BOOLEAN` | 布尔值 |
| 必填 | `detect_face` | `BOOLEAN` | 布尔值 |
| 必填 | `resolution_upscale_by` | `FLOAT` | 0.5 ～ 100 |
| 必填 | `bbox_detector` | `COMBO` | 下拉选项 |
| 必填 | `pose_estimator` | `COMBO` | 下拉选项 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-60"></a>

### Fake Scribble Preprocessor Provider (SEGS)

工作流标识 `FakeScribblePreprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

```mermaid
flowchart LR
    N["Fake Scribble Preprocessor Provider (SEGS)"]
    A["safe · BOOLEAN"] -->|必填| N
    N -->|输出| Z["SEGS_PREPROCESSOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `safe` | `BOOLEAN` | 布尔值 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
