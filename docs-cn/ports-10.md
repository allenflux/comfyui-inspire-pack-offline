# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-09.md)　·　[下一页](ports-11.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [RandomNoise (inspire)](#node-91) | `RandomNoise //Inspire` | 5 / 2 | `NOISE` |
| [KSampler Advanced Progress (Inspire)](#node-92) | `KSamplerAdvancedProgress //Inspire` | 17 / 2 | `LATENT` |
| [KSampler Progress (Inspire)](#node-93) | `KSamplerProgress //Inspire` | 14 / 1 | `LATENT` |
| [Conditioning Stretch (Inspire)](#node-94) | `ConditioningStretch //Inspire` | 5 / 0 | `CONDITIONING` |
| [Conditioning Upscale (Inspire)](#node-95) | `ConditioningUpscale //Inspire` | 2 / 0 | `CONDITIONING` |
| [Load Image (Inspire)](#node-96) | `LoadImage //Inspire` | 2 / 0 | `IMAGE` · `MASK` |
| [IPAdapter Model Helper (Inspire)](#node-97) | `IPAdapterModelHelper //Inspire` | 6 / 2 | `IPADAPTER_PIPE` · `IPADAPTER` · `CLIP_VISION` … |
| [Load Image Batch From Dir (Inspire)](#node-98) | `LoadImagesFromDir //Inspire` | 1 / 4 | `IMAGE` · `MASK` · `INT` |
| [Load Image List From Dir (Inspire)](#node-99) | `LoadImageListFromDir //Inspire` | 1 / 4 | `IMAGE` · `MASK` · `STRING` |
| [Scheduled CFGGuider (Inspire)](#node-100) | `ScheduledCFGGuider //Inspire` | 7 / 0 | `GUIDER` · `SIGMAS` |

<a name="node-91"></a>

### RandomNoise (inspire)

工作流标识 `RandomNoise //Inspire`　·　菜单 `InspirePack/a1111_compat`

```mermaid
flowchart LR
    N["RandomNoise (inspire)"]
    A["noise_seed · INT<br/>noise_mode · COMBO<br/>batch_seed_mode · COMBO<br/>variation_seed · INT<br/>另有 1 项"] -->|必填| N
    B["variation_method · COMBO<br/>internal_seed · INT"] -->|可选| N
    N -->|输出| Z["NOISE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 必填 | `batch_seed_mode` | `COMBO` | 下拉选项 |
| 必填 | `variation_seed` | `INT` | 整数 |
| 必填 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 可选 | `internal_seed` | `INT` | 整数 |
| 输出 1 | `NOISE` | `NOISE` | — |

<a name="node-92"></a>

### KSampler Advanced Progress (Inspire)

工作流标识 `KSamplerAdvancedProgress //Inspire`　·　菜单 `InspirePack/analysis`

```mermaid
flowchart LR
    N["KSampler Advanced Progress (Inspire)"]
    A["model · MODEL<br/>add_noise · BOOLEAN<br/>noise_seed · INT<br/>steps · INT<br/>另有 13 项"] -->|必填| N
    B["prev_progress_latent_opt · LATENT<br/>scheduler_func_opt · SCHEDULER_FUNC"] -->|可选| N
    N -->|输出| Z["latent · LATENT<br/>progress_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `add_noise` | `BOOLEAN` | 布尔值 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `end_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 必填 | `return_with_leftover_noise` | `BOOLEAN` | 布尔值 |
| 必填 | `interval` | `INT` | 1 ～ 10000 |
| 必填 | `omit_start_latent` | `BOOLEAN` | 布尔值 |
| 必填 | `omit_final_latent` | `BOOLEAN` | 布尔值 |
| 可选 | `prev_progress_latent_opt` | `LATENT` | 潜空间样本 |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `progress_latent` | `LATENT` | 潜空间样本 |

<a name="node-93"></a>

### KSampler Progress (Inspire)

工作流标识 `KSamplerProgress //Inspire`　·　菜单 `InspirePack/analysis`

```mermaid
flowchart LR
    N["KSampler Progress (Inspire)"]
    A["model · MODEL<br/>seed · INT<br/>steps · INT<br/>cfg · FLOAT<br/>另有 10 项"] -->|必填| N
    B["scheduler_func_opt · SCHEDULER_FUNC"] -->|可选| N
    N -->|输出| Z["latent · LATENT<br/>progress_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 必填 | `interval` | `INT` | 1 ～ 10000 |
| 必填 | `omit_start_latent` | `BOOLEAN` | 布尔值 |
| 必填 | `omit_final_latent` | `BOOLEAN` | 布尔值 |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `progress_latent` | `LATENT` | 潜空间样本 |

<a name="node-94"></a>

### Conditioning Stretch (Inspire)

工作流标识 `ConditioningStretch //Inspire`　·　菜单 `InspirePack/conditioning`

```mermaid
flowchart LR
    N["Conditioning Stretch (Inspire)"]
    A["conditioning · CONDITIONING<br/>resolutionX · INT<br/>resolutionY · INT<br/>newWidth · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `resolutionX` | `INT` | 64 ～ 16384 |
| 必填 | `resolutionY` | `INT` | 64 ～ 16384 |
| 必填 | `newWidth` | `INT` | 64 ～ 16384 |
| 必填 | `newHeight` | `INT` | 64 ～ 16384 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-95"></a>

### Conditioning Upscale (Inspire)

工作流标识 `ConditioningUpscale //Inspire`　·　菜单 `InspirePack/conditioning`

```mermaid
flowchart LR
    N["Conditioning Upscale (Inspire)"]
    A["conditioning · CONDITIONING<br/>scalar · INT"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `scalar` | `INT` | 1 ～ 100 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-96"></a>

### Load Image (Inspire)

工作流标识 `LoadImage //Inspire`　·　菜单 `InspirePack/image`

```mermaid
flowchart LR
    N["Load Image (Inspire)"]
    A["image · COMBO<br/>image_data · STRING"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `image_data` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-97"></a>

### IPAdapter Model Helper (Inspire)

工作流标识 `IPAdapterModelHelper //Inspire`　·　菜单 `InspirePack/models`

```mermaid
flowchart LR
    N["IPAdapter Model Helper (Inspire)"]
    A["model · MODEL<br/>preset · COMBO<br/>lora_strength_model · FLOAT<br/>lora_strength_clip · FLOAT<br/>另有 2 项"] -->|必填| N
    B["clip · CLIP<br/>insightface_model_name · COMBO"] -->|可选| N
    N -->|输出| Z["IPADAPTER_PIPE<br/>IPADAPTER<br/>CLIP_VISION<br/>INSIGHTFACE<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `lora_strength_model` | `FLOAT` | -20.0 ～ 20.0 |
| 必填 | `lora_strength_clip` | `FLOAT` | -20.0 ～ 20.0 |
| 必填 | `insightface_provider` | `COMBO` | 下拉选项 |
| 必填 | `cache_mode` | `COMBO` | 下拉选项 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `insightface_model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `IPADAPTER_PIPE` | `IPADAPTER_PIPE` | — |
| 输出 2 | `IPADAPTER` | `IPADAPTER` | — |
| 输出 3 | `CLIP_VISION` | `CLIP_VISION` | — |
| 输出 4 | `INSIGHTFACE` | `INSIGHTFACE` | — |
| 输出 5 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 6 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 7 | `insightface_cache_key` | `STRING` | 文本 |
| 输出 8 | `clip_vision_cache_key` | `STRING` | 文本 |

<a name="node-98"></a>

### Load Image Batch From Dir (Inspire)

工作流标识 `LoadImagesFromDir //Inspire`　·　菜单 `image`

```mermaid
flowchart LR
    N["Load Image Batch From Dir (Inspire)"]
    A["directory · STRING"] -->|必填| N
    B["image_load_cap · INT<br/>start_index · INT<br/>load_always · BOOLEAN<br/>sort_method · COMBO"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `directory` | `STRING` | 文本 |
| 可选 | `image_load_cap` | `INT` | 整数 |
| 可选 | `start_index` | `INT` | 整数 |
| 可选 | `load_always` | `BOOLEAN` | 布尔值 |
| 可选 | `sort_method` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `INT` | `INT` | 整数 |

<a name="node-99"></a>

### Load Image List From Dir (Inspire)

工作流标识 `LoadImageListFromDir //Inspire`　·　菜单 `image`

```mermaid
flowchart LR
    N["Load Image List From Dir (Inspire)"]
    A["directory · STRING"] -->|必填| N
    B["image_load_cap · INT<br/>start_index · INT<br/>load_always · BOOLEAN<br/>sort_method · COMBO"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>FILE PATH · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `directory` | `STRING` | 文本 |
| 可选 | `image_load_cap` | `INT` | 整数 |
| 可选 | `start_index` | `INT` | 整数 |
| 可选 | `load_always` | `BOOLEAN` | 布尔值 |
| 可选 | `sort_method` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `MASK` | `MASK` | 列表 |
| 输出 3 | `FILE PATH` | `STRING` | 列表 |

<a name="node-100"></a>

### Scheduled CFGGuider (Inspire)

工作流标识 `ScheduledCFGGuider //Inspire`　·　菜单 `sampling/custom_sampling/guiders`

```mermaid
flowchart LR
    N["Scheduled CFGGuider (Inspire)"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>sigmas · SIGMAS<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["GUIDER<br/>SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `from_cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `to_cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `schedule` | `COMBO` | 下拉选项 |
| 输出 1 | `GUIDER` | `GUIDER` | — |
| 输出 2 | `SIGMAS` | `SIGMAS` | 噪声强度序列 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-09.md)　·　[下一页](ports-11.md)
