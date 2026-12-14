# Inspire Pack · 接线图册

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

![Global Seed (Inspire) · 接线图](art/node-031.svg)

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

![Load Prompts From Dir (Inspire) · 接线图](art/node-032.svg)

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

![Load Prompts From File (Inspire) · 接线图](art/node-033.svg)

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

![Load Single Prompt From File (Inspire) · 接线图](art/node-034.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_file` | `COMBO` | 下拉选项 |
| 必填 | `index` | `INT` | 整数 |
| 可选 | `text_data_opt` | `STRING` | 文本 |
| 输出 1 | `ZIPPED_PROMPT` | `ZIPPED_PROMPT` | 列表 |

<a name="node-35"></a>

### Make Basic Pipe (Inspire)

工作流标识 `MakeBasicPipe //Inspire`　·　菜单 `InspirePack/Prompt`

![Make Basic Pipe (Inspire) · 接线图](art/node-035.svg)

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

![Prompt Builder (Inspire) · 接线图](art/node-036.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `category` | `COMBO` | 下拉选项 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-37"></a>

### Prompt Extractor (Inspire)

工作流标识 `PromptExtractor //Inspire`　·　菜单 `InspirePack/Prompt`

![Prompt Extractor (Inspire) · 接线图](art/node-037.svg)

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

![Seed Explorer (Inspire) · 接线图](art/node-038.svg)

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

![Seed Logger (Inspire) · 接线图](art/node-039.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `seeds` | `STRING` | 文本 |
| 必填 | `limit` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-40"></a>

### Unzip Prompt (Inspire)

工作流标识 `UnzipPrompt //Inspire`　·　菜单 `InspirePack/Prompt`

![Unzip Prompt (Inspire) · 接线图](art/node-040.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `zipped_prompt` | `ZIPPED_PROMPT` | — |
| 输出 1 | `positive` | `STRING` | 文本 |
| 输出 2 | `negative` | `STRING` | 文本 |
| 输出 3 | `name` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
