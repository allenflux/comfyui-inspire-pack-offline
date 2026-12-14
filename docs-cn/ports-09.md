# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)　·　[下一页](ports-10.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Remove ControlNet \[RegionalPrompts\] (Inspire)](#node-81) | `RemoveControlNetFromRegionalPrompts //Inspire` | 1 / 0 | `REGIONAL_PROMPTS` |
| [RGB Hex To HSV (Inspire)](#node-82) | `RGB_HexToHSV //Inspire` | 1 / 0 | `FLOAT` |
| [Select Nth Mask (Inspire)](#node-83) | `SelectNthMask //Inspire` | 2 / 0 | `MASK` |
| [ToIPAdapterPipe (Inspire)](#node-84) | `ToIPAdapterPipe //Inspire` | 2 / 2 | `IPADAPTER_PIPE` |
| [Concat Conditionings with Multiplier (Inspire)](#node-85) | `ConcatConditioningsWithMultiplier //Inspire` | 1 / 1 | `CONDITIONING` |
| [HyperTile (Inspire)](#node-86) | `HyperTile //Inspire` | 6 / 0 | `MODEL` |
| [KSampler (inspire)](#node-87) | `KSampler //Inspire` | 14 / 3 | `LATENT` |
| [KSampler \[pipe\] (inspire)](#node-88) | `KSamplerPipe //Inspire` | 12 / 2 | `LATENT` · `VAE` |
| [KSamplerAdvanced (inspire)](#node-89) | `KSamplerAdvanced //Inspire` | 17 / 4 | `LATENT` |
| [KSamplerAdvanced \[pipe\] (inspire)](#node-90) | `KSamplerAdvancedPipe //Inspire` | 15 / 3 | `LATENT` · `VAE` |

<a name="node-81"></a>

### Remove ControlNet \[RegionalPrompts\] (Inspire)

工作流标识 `RemoveControlNetFromRegionalPrompts //Inspire`　·　菜单 `InspirePack/Util`

```mermaid
flowchart LR
    N["Remove ControlNet  RegionalPrompts  (Inspire)"]
    A["regional_prompts · REGIONAL_PROMPTS"] -->|必填| N
    N -->|输出| Z["REGIONAL_PROMPTS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `regional_prompts` | `REGIONAL_PROMPTS` | — |
| 输出 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |

<a name="node-82"></a>

### RGB Hex To HSV (Inspire)

工作流标识 `RGB_HexToHSV //Inspire`　·　菜单 `InspirePack/Util`

```mermaid
flowchart LR
    N["RGB Hex To HSV (Inspire)"]
    A["rgb_hex · STRING"] -->|必填| N
    N -->|输出| Z["hue · FLOAT<br/>saturation · FLOAT<br/>value · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `rgb_hex` | `STRING` | 文本 |
| 输出 1 | `hue` | `FLOAT` | 浮点数 |
| 输出 2 | `saturation` | `FLOAT` | 浮点数 |
| 输出 3 | `value` | `FLOAT` | 浮点数 |

<a name="node-83"></a>

### Select Nth Mask (Inspire)

工作流标识 `SelectNthMask //Inspire`　·　菜单 `InspirePack/Util`

```mermaid
flowchart LR
    N["Select Nth Mask (Inspire)"]
    A["masks · MASK<br/>idx · INT"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `idx` | `INT` | 整数 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-84"></a>

### ToIPAdapterPipe (Inspire)

工作流标识 `ToIPAdapterPipe //Inspire`　·　菜单 `InspirePack/Util`

```mermaid
flowchart LR
    N["ToIPAdapterPipe (Inspire)"]
    A["ipadapter · IPADAPTER<br/>model · MODEL"] -->|必填| N
    B["clip_vision · CLIP_VISION<br/>insightface · INSIGHTFACE"] -->|可选| N
    N -->|输出| Z["IPADAPTER_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 可选 | `insightface` | `INSIGHTFACE` | — |
| 输出 1 | `IPADAPTER_PIPE` | `IPADAPTER_PIPE` | — |

<a name="node-85"></a>

### Concat Conditionings with Multiplier (Inspire)

工作流标识 `ConcatConditioningsWithMultiplier //Inspire`　·　菜单 `InspirePack/__for_testing`

```mermaid
flowchart LR
    N["Concat Conditionings with Multiplier (Inspire)"]
    A["conditioning1 · CONDITIONING"] -->|必填| N
    B["multiplier1 · FLOAT"] -->|可选| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning1` | `CONDITIONING` | 条件数据 |
| 可选 | `multiplier1` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-86"></a>

### HyperTile (Inspire)

工作流标识 `HyperTile //Inspire`　·　菜单 `InspirePack/__for_testing`

```mermaid
flowchart LR
    N["HyperTile (Inspire)"]
    A["model · MODEL<br/>tile_size · INT<br/>swap_size · INT<br/>max_depth · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `tile_size` | `INT` | 1 ～ 2048 |
| 必填 | `swap_size` | `INT` | 1 ～ 128 |
| 必填 | `max_depth` | `INT` | 0 ～ 10 |
| 必填 | `scale_depth` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-87"></a>

### KSampler (inspire)

工作流标识 `KSampler //Inspire`　·　菜单 `InspirePack/a1111_compat`

```mermaid
flowchart LR
    N["KSampler (inspire)"]
    A["model · MODEL<br/>seed · INT<br/>steps · INT<br/>cfg · FLOAT<br/>另有 10 项"] -->|必填| N
    B["variation_method · COMBO<br/>scheduler_func_opt · SCHEDULER_FUNC<br/>internal_seed · INT"] -->|可选| N
    N -->|输出| Z["LATENT"]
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
| 必填 | `batch_seed_mode` | `COMBO` | 下拉选项 |
| 必填 | `variation_seed` | `INT` | 整数 |
| 必填 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 可选 | `internal_seed` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-88"></a>

### KSampler \[pipe\] (inspire)

工作流标识 `KSamplerPipe //Inspire`　·　菜单 `InspirePack/a1111_compat`

```mermaid
flowchart LR
    N["KSampler  pipe  (inspire)"]
    A["basic_pipe · BASIC_PIPE<br/>seed · INT<br/>steps · INT<br/>cfg · FLOAT<br/>另有 8 项"] -->|必填| N
    B["scheduler_func_opt · SCHEDULER_FUNC<br/>internal_seed · INT"] -->|可选| N
    N -->|输出| Z["LATENT<br/>VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `basic_pipe` | `BASIC_PIPE` | — |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 必填 | `batch_seed_mode` | `COMBO` | 下拉选项 |
| 必填 | `variation_seed` | `INT` | 整数 |
| 必填 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 可选 | `internal_seed` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-89"></a>

### KSamplerAdvanced (inspire)

工作流标识 `KSamplerAdvanced //Inspire`　·　菜单 `InspirePack/a1111_compat`

```mermaid
flowchart LR
    N["KSamplerAdvanced (inspire)"]
    A["model · MODEL<br/>add_noise · BOOLEAN<br/>noise_seed · INT<br/>steps · INT<br/>另有 13 项"] -->|必填| N
    B["variation_method · COMBO<br/>noise_opt · NOISE_IMAGE<br/>scheduler_func_opt · SCHEDULER_FUNC<br/>internal_seed · INT"] -->|可选| N
    N -->|输出| Z["LATENT"]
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
| 必填 | `batch_seed_mode` | `COMBO` | 下拉选项 |
| 必填 | `variation_seed` | `INT` | 整数 |
| 必填 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 可选 | `noise_opt` | `NOISE_IMAGE` | — |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 可选 | `internal_seed` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-90"></a>

### KSamplerAdvanced \[pipe\] (inspire)

工作流标识 `KSamplerAdvancedPipe //Inspire`　·　菜单 `InspirePack/a1111_compat`

```mermaid
flowchart LR
    N["KSamplerAdvanced  pipe  (inspire)"]
    A["basic_pipe · BASIC_PIPE<br/>add_noise · BOOLEAN<br/>noise_seed · INT<br/>steps · INT<br/>另有 11 项"] -->|必填| N
    B["noise_opt · NOISE_IMAGE<br/>scheduler_func_opt · SCHEDULER_FUNC<br/>internal_seed · INT"] -->|可选| N
    N -->|输出| Z["LATENT<br/>VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `basic_pipe` | `BASIC_PIPE` | — |
| 必填 | `add_noise` | `BOOLEAN` | 布尔值 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `end_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 必填 | `return_with_leftover_noise` | `BOOLEAN` | 布尔值 |
| 必填 | `batch_seed_mode` | `COMBO` | 下拉选项 |
| 必填 | `variation_seed` | `INT` | 整数 |
| 必填 | `variation_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `noise_opt` | `NOISE_IMAGE` | — |
| 可选 | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| 可选 | `internal_seed` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `VAE` | `VAE` | 图像编解码器 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)　·　[下一页](ports-10.md)
