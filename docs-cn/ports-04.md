# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Global Seed (Inspire)](#node-31) | `GlobalSeed //Inspire` | 4 / 0 | 执行终点 |
| [Load Prompts From Dir (Inspire)](#node-32) | `LoadPromptsFromDir //Inspire` | 1 / 3 | `ZIPPED_PROMPT` · `INT` |
| [Load Prompts From File (Inspire)](#node-33) | `LoadPromptsFromFile //Inspire` | 1 / 4 | `ZIPPED_PROMPT` · `INT` |
| [Load Single Prompt From File (Inspire)](#node-34) | `LoadSinglePromptFromFile //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |
| [Make Basic Pipe (Inspire)](#node-35) | `MakeBasicPipe //Inspire` | 14 / 1 | `BASIC_PIPE` · `STRING` |
| [Prompt Builder (Inspire)](#node-36) | `PromptBuilder //Inspire` | 3 / 0 | `STRING` |
| [Prompt Extractor (Inspire)](#node-37) | `PromptExtractor //Inspire` | 4 / 0 | `STRING` |
| [Seed Explorer (Inspire)](#node-38) | `SeedExplorer //Inspire` | 7 / 2 | `NOISE_IMAGE` |
| [Seed Logger (Inspire)](#node-39) | `SeedLogger //Inspire` | 3 / 0 | 执行终点 |
| [Unzip Prompt (Inspire)](#node-40) | `UnzipPrompt //Inspire` | 1 / 0 | `STRING` |

<a name="node-31"></a>

### Global Seed (Inspire)

工作流标识 `GlobalSeed //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Global Seed (Inspire)"]
    A["value · INT<br/>mode · BOOLEAN<br/>action · COMBO<br/>last_seed · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 必填 | `mode` | `BOOLEAN` | 布尔值 |
| 必填 | `action` | `COMBO` | 下拉选项 |
| 必填 | `last_seed` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-32"></a>

### Load Prompts From Dir (Inspire)

工作流标识 `LoadPromptsFromDir //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Load Prompts From Dir (Inspire)"]
    A["prompt_dir · COMBO"] -->|必填| N
    B["reload · BOOLEAN<br/>load_cap · INT<br/>start_index · INT"] -->|可选| N
    N -->|输出| Z["zipped_prompt · ZIPPED_PROMPT<br/>count · INT<br/>remaining_count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_dir` | `COMBO` | 下拉选项 |
| 可选 | `reload` | `BOOLEAN` | 布尔值 |
| 可选 | `load_cap` | `INT` | 整数 |
| 可选 | `start_index` | `INT` | 整数 |
| 输出 1 | `zipped_prompt` | `ZIPPED_PROMPT` | 列表 |
| 输出 2 | `count` | `INT` | 整数 |
| 输出 3 | `remaining_count` | `INT` | 整数 |

<a name="node-33"></a>

### Load Prompts From File (Inspire)

工作流标识 `LoadPromptsFromFile //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Load Prompts From File (Inspire)"]
    A["prompt_file · COMBO"] -->|必填| N
    B["text_data_opt · STRING<br/>reload · BOOLEAN<br/>load_cap · INT<br/>start_index · INT"] -->|可选| N
    N -->|输出| Z["zipped_prompt · ZIPPED_PROMPT<br/>count · INT<br/>remaining_count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_file` | `COMBO` | 下拉选项 |
| 可选 | `text_data_opt` | `STRING` | 文本 |
| 可选 | `reload` | `BOOLEAN` | 布尔值 |
| 可选 | `load_cap` | `INT` | 整数 |
| 可选 | `start_index` | `INT` | 整数 |
| 输出 1 | `zipped_prompt` | `ZIPPED_PROMPT` | 列表 |
| 输出 2 | `count` | `INT` | 整数 |
| 输出 3 | `remaining_count` | `INT` | 整数 |

<a name="node-34"></a>

### Load Single Prompt From File (Inspire)

工作流标识 `LoadSinglePromptFromFile //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Load Single Prompt From File (Inspire)"]
    A["prompt_file · COMBO<br/>index · INT"] -->|必填| N
    B["text_data_opt · STRING"] -->|可选| N
    N -->|输出| Z["ZIPPED_PROMPT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_file` | `COMBO` | 下拉选项 |
| 必填 | `index` | `INT` | 整数 |
| 可选 | `text_data_opt` | `STRING` | 文本 |
| 输出 1 | `ZIPPED_PROMPT` | `ZIPPED_PROMPT` | 列表 |

<a name="node-35"></a>

### Make Basic Pipe (Inspire)

工作流标识 `MakeBasicPipe //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Make Basic Pipe (Inspire)"]
    A["ckpt_name · COMBO<br/>ckpt_key_opt · STRING<br/>positive_wildcard_text · STRING<br/>negative_wildcard_text · STRING<br/>另有 10 项"] -->|必填| N
    B["vae_opt · VAE"] -->|可选| N
    N -->|输出| Z["basic_pipe · BASIC_PIPE<br/>cache_key · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_key_opt` | `STRING` | 文本 |
| 必填 | `positive_wildcard_text` | `STRING` | 文本 |
| 必填 | `negative_wildcard_text` | `STRING` | 文本 |
| 必填 | `Add selection to` | `BOOLEAN` | 布尔值 |
| 必填 | `Select to add LoRA` | `COMBO` | 下拉选项 |
| 必填 | `Select to add Wildcard` | `COMBO` | 下拉选项 |
| 必填 | `wildcard_mode` | `COMBO` | 下拉选项 |
| 必填 | `positive_populated_text` | `STRING` | 文本 |
| 必填 | `negative_populated_text` | `STRING` | 文本 |
| 必填 | `token_normalization` | `COMBO` | 下拉选项 |
| 必填 | `weight_interpretation` | `COMBO` | 下拉选项 |
| 必填 | `stop_at_clip_layer` | `INT` | -24 ～ -1 |
| 必填 | `seed` | `INT` | 整数 |
| 可选 | `vae_opt` | `VAE` | 图像编解码器 |
| 输出 1 | `basic_pipe` | `BASIC_PIPE` | — |
| 输出 2 | `cache_key` | `STRING` | 文本 |

<a name="node-36"></a>

### Prompt Builder (Inspire)

工作流标识 `PromptBuilder //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Prompt Builder (Inspire)"]
    A["category · COMBO<br/>preset · COMBO<br/>text · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `category` | `COMBO` | 下拉选项 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-37"></a>

### Prompt Extractor (Inspire)

工作流标识 `PromptExtractor //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Prompt Extractor (Inspire)"]
    A["image · COMBO<br/>positive_id · STRING<br/>negative_id · STRING<br/>info · STRING"] -->|必填| N
    N -->|输出| Z["positive · STRING<br/>negative · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `positive_id` | `STRING` | 文本 |
| 必填 | `negative_id` | `STRING` | 文本 |
| 必填 | `info` | `STRING` | 文本 |
| 输出 1 | `positive` | `STRING` | 文本 |
| 输出 2 | `negative` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-38"></a>

### Seed Explorer (Inspire)

工作流标识 `SeedExplorer //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Seed Explorer (Inspire)"]
    A["latent · LATENT<br/>seed_prompt · STRING<br/>enable_additional · BOOLEAN<br/>additional_seed · INT<br/>另有 3 项"] -->|必填| N
    B["variation_method · COMBO<br/>model · MODEL"] -->|可选| N
    N -->|输出| Z["NOISE_IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `seed_prompt` | `STRING` | 文本 |
| 必填 | `enable_additional` | `BOOLEAN` | 布尔值 |
| 必填 | `additional_seed` | `INT` | 整数 |
| 必填 | `additional_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `noise_mode` | `COMBO` | 下拉选项 |
| 必填 | `initial_batch_seed_mode` | `COMBO` | 下拉选项 |
| 可选 | `variation_method` | `COMBO` | 下拉选项 |
| 可选 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |

<a name="node-39"></a>

### Seed Logger (Inspire)

工作流标识 `SeedLogger //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Seed Logger (Inspire)"]
    A["seed · INT<br/>seeds · STRING<br/>limit · INT"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `seeds` | `STRING` | 文本 |
| 必填 | `limit` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-40"></a>

### Unzip Prompt (Inspire)

工作流标识 `UnzipPrompt //Inspire`　·　菜单 `InspirePack/Prompt`

```mermaid
flowchart LR
    N["Unzip Prompt (Inspire)"]
    A["zipped_prompt · ZIPPED_PROMPT"] -->|必填| N
    N -->|输出| Z["positive · STRING<br/>negative · STRING<br/>name · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `zipped_prompt` | `ZIPPED_PROMPT` | — |
| 输出 1 | `positive` | `STRING` | 文本 |
| 输出 2 | `negative` | `STRING` | 文本 |
| 输出 3 | `name` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
