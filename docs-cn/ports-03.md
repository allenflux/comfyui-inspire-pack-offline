# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply LoRA Block Weight](#node-21) | `ApplyLBW //Inspire` | 5 / 0 | `MODEL` · `CLIP` |
| [Load LoRA Block Weight](#node-22) | `LoadLBW //Inspire` | 1 / 0 | `LBW_MODEL` |
| [LoRA Block Info](#node-23) | `LoraBlockInfo //Inspire` | 4 / 0 | 执行终点 |
| [LoRA Loader (Block Weight)](#node-24) | `LoraLoaderBlockWeight //Inspire` | 13 / 0 | `MODEL` · `CLIP` · `STRING` |
| [Make LoRA Block Weight](#node-25) | `MakeLBW //Inspire` | 11 / 0 | `LBW_MODEL` · `STRING` |
| [Save LoRA Block Weight](#node-26) | `SaveLBW //Inspire` | 2 / 0 | 执行终点 |
| [XY Input: LoRA Block Weight](#node-27) | `XY Input: Lora Block Weight //Inspire` | 14 / 0 | `XY` |
| [Bind \[ImageList, PromptList\] (Inspire)](#node-28) | `BindImageListPromptList //Inspire` | 4 / 0 | `IMAGE` · `STRING` |
| [Composite Noise (Inspire)](#node-29) | `CompositeNoise //Inspire` | 5 / 0 | `NOISE_IMAGE` |
| [Global Sampler (Inspire)](#node-30) | `GlobalSampler //Inspire` | 2 / 0 | 执行终点 |

<a name="node-21"></a>

### Apply LoRA Block Weight

工作流标识 `ApplyLBW //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["Apply LoRA Block Weight"]
    A["model · MODEL<br/>clip · CLIP<br/>strength_model · FLOAT<br/>strength_clip · FLOAT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lbw_model` | `LBW_MODEL` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-22"></a>

### Load LoRA Block Weight

工作流标识 `LoadLBW //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["Load LoRA Block Weight"]
    A["lbw_model · COMBO"] -->|必填| N
    N -->|输出| Z["LBW_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lbw_model` | `COMBO` | 下拉选项 |
| 输出 1 | `LBW_MODEL` | `LBW_MODEL` | — |

<a name="node-23"></a>

### LoRA Block Info

工作流标识 `LoraBlockInfo //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["LoRA Block Info"]
    A["model · MODEL<br/>clip · CLIP<br/>lora_name · COMBO<br/>block_info · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `block_info` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-24"></a>

### LoRA Loader (Block Weight)

工作流标识 `LoraLoaderBlockWeight //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["LoRA Loader (Block Weight)"]
    A["model · MODEL<br/>clip · CLIP<br/>category_filter · COMBO<br/>lora_name · COMBO<br/>另有 9 项"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>clip · CLIP<br/>populated_vector · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `category_filter` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `inverse` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `A` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `B` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `block_vector` | `STRING` | 文本 |
| 必填 | `bypass` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `clip` | `CLIP` | 文本编码器 |
| 输出 3 | `populated_vector` | `STRING` | 文本 |

<a name="node-25"></a>

### Make LoRA Block Weight

工作流标识 `MakeLBW //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["Make LoRA Block Weight"]
    A["model · MODEL<br/>clip · CLIP<br/>category_filter · COMBO<br/>lora_name · COMBO<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["lbw_model · LBW_MODEL<br/>populated_vector · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `category_filter` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `inverse` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `A` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `B` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `block_vector` | `STRING` | 文本 |
| 必填 | `bypass` | `BOOLEAN` | 布尔值 |
| 输出 1 | `lbw_model` | `LBW_MODEL` | — |
| 输出 2 | `populated_vector` | `STRING` | 文本 |

<a name="node-26"></a>

### Save LoRA Block Weight

工作流标识 `SaveLBW //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["Save LoRA Block Weight"]
    A["lbw_model · LBW_MODEL<br/>filename_prefix · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lbw_model` | `LBW_MODEL` | — |
| 必填 | `filename_prefix` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-27"></a>

### XY Input: LoRA Block Weight

工作流标识 `XY Input: Lora Block Weight //Inspire`　·　菜单 `InspirePack/LoraBlockWeight`

```mermaid
flowchart LR
    N["XY Input  LoRA Block Weight"]
    A["category_filter · COMBO<br/>lora_name · COMBO<br/>strength_model · FLOAT<br/>strength_clip · FLOAT<br/>另有 10 项"] -->|必填| N
    N -->|输出| Z["X (vectors) · XY<br/>Y (effect_compares) · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `category_filter` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `inverse` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `A` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `B` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `block_vectors` | `STRING` | 文本 |
| 必填 | `heatmap_palette` | `COMBO` | 下拉选项 |
| 必填 | `heatmap_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `heatmap_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `xyplot_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `X (vectors)` | `XY` | — |
| 输出 2 | `Y (effect_compares)` | `XY` | — |

<a name="node-28"></a>

### Bind \[ImageList, PromptList\] (Inspire)

工作流标识 `BindImageListPromptList //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Bind  ImageList  PromptList  (Inspire)"]
    A["images · IMAGE<br/>zipped_prompts · ZIPPED_PROMPT<br/>default_positive · STRING<br/>default_negative · STRING"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>positive · STRING<br/>negative · STRING<br/>prompt_label · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `zipped_prompts` | `ZIPPED_PROMPT` | — |
| 必填 | `default_positive` | `STRING` | 文本 |
| 必填 | `default_negative` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 列表 |
| 输出 2 | `positive` | `STRING` | 列表 |
| 输出 3 | `negative` | `STRING` | 列表 |
| 输出 4 | `prompt_label` | `STRING` | 文本 |

<a name="node-29"></a>

### Composite Noise (Inspire)

工作流标识 `CompositeNoise //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Composite Noise (Inspire)"]
    A["destination · NOISE_IMAGE<br/>source · NOISE_IMAGE<br/>mode · COMBO<br/>x · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["NOISE_IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `destination` | `NOISE_IMAGE` | — |
| 必填 | `source` | `NOISE_IMAGE` | — |
| 必填 | `mode` | `COMBO` | `center` / `left-top` / `right-top` / `left-bottom` / `right-bottom` / `xy` |
| 必填 | `x` | `INT` | 0 ～ 16384 |
| 必填 | `y` | `INT` | 0 ～ 16384 |
| 输出 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |

<a name="node-30"></a>

### Global Sampler (Inspire)

工作流标识 `GlobalSampler //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Global Sampler (Inspire)"]
    A["sampler_name · COMBO<br/>scheduler · COMBO"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
