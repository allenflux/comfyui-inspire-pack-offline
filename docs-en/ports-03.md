# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply LoRA Block Weight](#node-21) | `ApplyLBW //Inspire` | 5 / 0 | `MODEL` · `CLIP` |
| [Load LoRA Block Weight](#node-22) | `LoadLBW //Inspire` | 1 / 0 | `LBW_MODEL` |
| [LoRA Block Info](#node-23) | `LoraBlockInfo //Inspire` | 4 / 0 | Output node |
| [LoRA Loader (Block Weight)](#node-24) | `LoraLoaderBlockWeight //Inspire` | 13 / 0 | `MODEL` · `CLIP` · `STRING` |
| [Make LoRA Block Weight](#node-25) | `MakeLBW //Inspire` | 11 / 0 | `LBW_MODEL` · `STRING` |
| [Save LoRA Block Weight](#node-26) | `SaveLBW //Inspire` | 2 / 0 | Output node |
| [XY Input: LoRA Block Weight](#node-27) | `XY Input: Lora Block Weight //Inspire` | 14 / 0 | `XY` |
| [Bind \[ImageList, PromptList\] (Inspire)](#node-28) | `BindImageListPromptList //Inspire` | 4 / 0 | `IMAGE` · `STRING` |
| [Composite Noise (Inspire)](#node-29) | `CompositeNoise //Inspire` | 5 / 0 | `NOISE_IMAGE` |
| [Global Sampler (Inspire)](#node-30) | `GlobalSampler //Inspire` | 2 / 0 | Output node |

<a name="node-21"></a>

### Apply LoRA Block Weight

Workflow ID `ApplyLBW //Inspire` · Menu `InspirePack/LoraBlockWeight`

![Apply LoRA Block Weight · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Required | `lbw_model` | `LBW_MODEL` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |

<a name="node-22"></a>

### Load LoRA Block Weight

Workflow ID `LoadLBW //Inspire` · Menu `InspirePack/LoraBlockWeight`

![Load LoRA Block Weight · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lbw_model` | `COMBO` | Dropdown |
| Output 1 | `LBW_MODEL` | `LBW_MODEL` | — |

<a name="node-23"></a>

### LoRA Block Info

Workflow ID `LoraBlockInfo //Inspire` · Menu `InspirePack/LoraBlockWeight`

![LoRA Block Info · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `block_info` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-24"></a>

### LoRA Loader (Block Weight)

Workflow ID `LoraLoaderBlockWeight //Inspire` · Menu `InspirePack/LoraBlockWeight`

![LoRA Loader (Block Weight) · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `category_filter` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Required | `inverse` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `A` | `FLOAT` | -10.0 to 10.0 |
| Required | `B` | `FLOAT` | -10.0 to 10.0 |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `block_vector` | `STRING` | Text |
| Required | `bypass` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `clip` | `CLIP` | Text encoder |
| Output 3 | `populated_vector` | `STRING` | Text |

<a name="node-25"></a>

### Make LoRA Block Weight

Workflow ID `MakeLBW //Inspire` · Menu `InspirePack/LoraBlockWeight`

![Make LoRA Block Weight · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `category_filter` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `inverse` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `A` | `FLOAT` | -10.0 to 10.0 |
| Required | `B` | `FLOAT` | -10.0 to 10.0 |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `block_vector` | `STRING` | Text |
| Required | `bypass` | `BOOLEAN` | Boolean |
| Output 1 | `lbw_model` | `LBW_MODEL` | — |
| Output 2 | `populated_vector` | `STRING` | Text |

<a name="node-26"></a>

### Save LoRA Block Weight

Workflow ID `SaveLBW //Inspire` · Menu `InspirePack/LoraBlockWeight`

![Save LoRA Block Weight · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lbw_model` | `LBW_MODEL` | — |
| Required | `filename_prefix` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-27"></a>

### XY Input: LoRA Block Weight

Workflow ID `XY Input: Lora Block Weight //Inspire` · Menu `InspirePack/LoraBlockWeight`

![XY Input: LoRA Block Weight · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `category_filter` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Required | `inverse` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `A` | `FLOAT` | -10.0 to 10.0 |
| Required | `B` | `FLOAT` | -10.0 to 10.0 |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `block_vectors` | `STRING` | Text |
| Required | `heatmap_palette` | `COMBO` | Dropdown |
| Required | `heatmap_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `heatmap_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `xyplot_mode` | `COMBO` | Dropdown |
| Output 1 | `X (vectors)` | `XY` | — |
| Output 2 | `Y (effect_compares)` | `XY` | — |

<a name="node-28"></a>

### Bind \[ImageList, PromptList\] (Inspire)

Workflow ID `BindImageListPromptList //Inspire` · Menu `InspirePack/Prompt`

![Bind (ImageList, PromptList) (Inspire) · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `zipped_prompts` | `ZIPPED_PROMPT` | — |
| Required | `default_positive` | `STRING` | Text |
| Required | `default_negative` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | List |
| Output 2 | `positive` | `STRING` | List |
| Output 3 | `negative` | `STRING` | List |
| Output 4 | `prompt_label` | `STRING` | Text |

<a name="node-29"></a>

### Composite Noise (Inspire)

Workflow ID `CompositeNoise //Inspire` · Menu `InspirePack/Prompt`

![Composite Noise (Inspire) · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `destination` | `NOISE_IMAGE` | — |
| Required | `source` | `NOISE_IMAGE` | — |
| Required | `mode` | `COMBO` | `center` / `left-top` / `right-top` / `left-bottom` / `right-bottom` / `xy` |
| Required | `x` | `INT` | 0 to 16384 |
| Required | `y` | `INT` | 0 to 16384 |
| Output 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |

<a name="node-30"></a>

### Global Sampler (Inspire)

Workflow ID `GlobalSampler //Inspire` · Menu `InspirePack/Prompt`

![Global Sampler (Inspire) · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |

This node can serve as a workflow output.

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
