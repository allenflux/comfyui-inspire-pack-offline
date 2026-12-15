# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Global Seed (Inspire)](#node-31) | `GlobalSeed //Inspire` | 4 / 0 | Output node |
| [Load Prompts From Dir (Inspire)](#node-32) | `LoadPromptsFromDir //Inspire` | 1 / 3 | `ZIPPED_PROMPT` · `INT` |
| [Load Prompts From File (Inspire)](#node-33) | `LoadPromptsFromFile //Inspire` | 1 / 4 | `ZIPPED_PROMPT` · `INT` |
| [Load Single Prompt From File (Inspire)](#node-34) | `LoadSinglePromptFromFile //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |
| [Make Basic Pipe (Inspire)](#node-35) | `MakeBasicPipe //Inspire` | 14 / 1 | `BASIC_PIPE` · `STRING` |
| [Prompt Builder (Inspire)](#node-36) | `PromptBuilder //Inspire` | 3 / 0 | `STRING` |
| [Prompt Extractor (Inspire)](#node-37) | `PromptExtractor //Inspire` | 4 / 0 | `STRING` |
| [Seed Explorer (Inspire)](#node-38) | `SeedExplorer //Inspire` | 7 / 2 | `NOISE_IMAGE` |
| [Seed Logger (Inspire)](#node-39) | `SeedLogger //Inspire` | 3 / 0 | Output node |
| [Unzip Prompt (Inspire)](#node-40) | `UnzipPrompt //Inspire` | 1 / 0 | `STRING` |

<a name="node-31"></a>

### Global Seed (Inspire)

Workflow ID `GlobalSeed //Inspire` · Menu `InspirePack/Prompt`

![Global Seed (Inspire) · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `INT` | Integer |
| Required | `mode` | `BOOLEAN` | Boolean |
| Required | `action` | `COMBO` | Dropdown |
| Required | `last_seed` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-32"></a>

### Load Prompts From Dir (Inspire)

Workflow ID `LoadPromptsFromDir //Inspire` · Menu `InspirePack/Prompt`

![Load Prompts From Dir (Inspire) · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt_dir` | `COMBO` | Dropdown |
| Optional | `reload` | `BOOLEAN` | Boolean |
| Optional | `load_cap` | `INT` | Integer |
| Optional | `start_index` | `INT` | Integer |
| Output 1 | `zipped_prompt` | `ZIPPED_PROMPT` | List |
| Output 2 | `count` | `INT` | Integer |
| Output 3 | `remaining_count` | `INT` | Integer |

<a name="node-33"></a>

### Load Prompts From File (Inspire)

Workflow ID `LoadPromptsFromFile //Inspire` · Menu `InspirePack/Prompt`

![Load Prompts From File (Inspire) · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt_file` | `COMBO` | Dropdown |
| Optional | `text_data_opt` | `STRING` | Text |
| Optional | `reload` | `BOOLEAN` | Boolean |
| Optional | `load_cap` | `INT` | Integer |
| Optional | `start_index` | `INT` | Integer |
| Output 1 | `zipped_prompt` | `ZIPPED_PROMPT` | List |
| Output 2 | `count` | `INT` | Integer |
| Output 3 | `remaining_count` | `INT` | Integer |

<a name="node-34"></a>

### Load Single Prompt From File (Inspire)

Workflow ID `LoadSinglePromptFromFile //Inspire` · Menu `InspirePack/Prompt`

![Load Single Prompt From File (Inspire) · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt_file` | `COMBO` | Dropdown |
| Required | `index` | `INT` | Integer |
| Optional | `text_data_opt` | `STRING` | Text |
| Output 1 | `ZIPPED_PROMPT` | `ZIPPED_PROMPT` | List |

<a name="node-35"></a>

### Make Basic Pipe (Inspire)

Workflow ID `MakeBasicPipe //Inspire` · Menu `InspirePack/Prompt`

![Make Basic Pipe (Inspire) · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Required | `ckpt_key_opt` | `STRING` | Text |
| Required | `positive_wildcard_text` | `STRING` | Text |
| Required | `negative_wildcard_text` | `STRING` | Text |
| Required | `Add selection to` | `BOOLEAN` | Boolean |
| Required | `Select to add LoRA` | `COMBO` | Dropdown |
| Required | `Select to add Wildcard` | `COMBO` | Dropdown |
| Required | `wildcard_mode` | `COMBO` | Dropdown |
| Required | `positive_populated_text` | `STRING` | Text |
| Required | `negative_populated_text` | `STRING` | Text |
| Required | `token_normalization` | `COMBO` | Dropdown |
| Required | `weight_interpretation` | `COMBO` | Dropdown |
| Required | `stop_at_clip_layer` | `INT` | -24 to -1 |
| Required | `seed` | `INT` | Integer |
| Optional | `vae_opt` | `VAE` | VAE |
| Output 1 | `basic_pipe` | `BASIC_PIPE` | — |
| Output 2 | `cache_key` | `STRING` | Text |

<a name="node-36"></a>

### Prompt Builder (Inspire)

Workflow ID `PromptBuilder //Inspire` · Menu `InspirePack/Prompt`

![Prompt Builder (Inspire) · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `category` | `COMBO` | Dropdown |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `text` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-37"></a>

### Prompt Extractor (Inspire)

Workflow ID `PromptExtractor //Inspire` · Menu `InspirePack/Prompt`

![Prompt Extractor (Inspire) · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Required | `positive_id` | `STRING` | Text |
| Required | `negative_id` | `STRING` | Text |
| Required | `info` | `STRING` | Text |
| Output 1 | `positive` | `STRING` | Text |
| Output 2 | `negative` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-38"></a>

### Seed Explorer (Inspire)

Workflow ID `SeedExplorer //Inspire` · Menu `InspirePack/Prompt`

![Seed Explorer (Inspire) · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `seed_prompt` | `STRING` | Text |
| Required | `enable_additional` | `BOOLEAN` | Boolean |
| Required | `additional_seed` | `INT` | Integer |
| Required | `additional_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Required | `initial_batch_seed_mode` | `COMBO` | Dropdown |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Optional | `model` | `MODEL` | Diffusion model |
| Output 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |

<a name="node-39"></a>

### Seed Logger (Inspire)

Workflow ID `SeedLogger //Inspire` · Menu `InspirePack/Prompt`

![Seed Logger (Inspire) · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Required | `seeds` | `STRING` | Text |
| Required | `limit` | `INT` | Integer |

This node can serve as a workflow output.

<a name="node-40"></a>

### Unzip Prompt (Inspire)

Workflow ID `UnzipPrompt //Inspire` · Menu `InspirePack/Prompt`

![Unzip Prompt (Inspire) · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `zipped_prompt` | `ZIPPED_PROMPT` | — |
| Output 1 | `positive` | `STRING` | Text |
| Output 2 | `negative` | `STRING` | Text |
| Output 3 | `name` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
