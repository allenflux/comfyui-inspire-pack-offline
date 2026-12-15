# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Wildcard Encode (Inspire)](#node-41) | `WildcardEncode //Inspire` | 10 / 0 | `MODEL` · `CLIP` · `CONDITIONING` … |
| [Zip Prompt (Inspire)](#node-42) | `ZipPrompt //Inspire` | 2 / 1 | `ZIPPED_PROMPT` |
| [Apply Regional IPAdapters (Inspire)](#node-43) | `ApplyRegionalIPAdapters //Inspire` | 2 / 0 | `MODEL` |
| [Color Mask To Depth Mask (Inspire)](#node-44) | `ColorMaskToDepthMask //Inspire` | 5 / 0 | `MASK` |
| [Regional CFG (Inspire)](#node-45) | `RegionalCFG //Inspire` | 2 / 0 | `MODEL` |
| [Regional Conditioning By Color Mask (Inspire)](#node-46) | `RegionalConditioningColorMask //Inspire` | 6 / 1 | `CONDITIONING` · `MASK` |
| [Regional Conditioning Simple (Inspire)](#node-47) | `RegionalConditioningSimple //Inspire` | 5 / 0 | `CONDITIONING` |
| [Regional IPAdapter By Color Mask (Inspire)](#node-48) | `RegionalIPAdapterColorMask //Inspire` | 9 / 4 | `REGIONAL_IPADAPTER` · `MASK` |
| [Regional IPAdapter Encoded By Color Mask (Inspire)](#node-49) | `RegionalIPAdapterEncodedColorMask //Inspire` | 8 / 1 | `REGIONAL_IPADAPTER` · `MASK` |
| [Regional IPAdapter Encoded Mask (Inspire)](#node-50) | `RegionalIPAdapterEncodedMask //Inspire` | 7 / 1 | `REGIONAL_IPADAPTER` |

<a name="node-41"></a>

### Wildcard Encode (Inspire)

Workflow ID `WildcardEncode //Inspire` · Menu `InspirePack/Prompt`

![Wildcard Encode (Inspire) · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `token_normalization` | `COMBO` | Dropdown |
| Required | `weight_interpretation` | `COMBO` | Dropdown |
| Required | `wildcard_text` | `STRING` | Text |
| Required | `populated_text` | `STRING` | Text |
| Required | `mode` | `COMBO` | `populate` / `fixed` / `reproduce` |
| Required | `Select to add LoRA` | `COMBO` | Dropdown |
| Required | `Select to add Wildcard` | `COMBO` | Dropdown |
| Required | `seed` | `INT` | Integer |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `clip` | `CLIP` | Text encoder |
| Output 3 | `conditioning` | `CONDITIONING` | Conditioning |
| Output 4 | `populated_text` | `STRING` | Text |

<a name="node-42"></a>

### Zip Prompt (Inspire)

Workflow ID `ZipPrompt //Inspire` · Menu `InspirePack/Prompt`

![Zip Prompt (Inspire) · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `STRING` | Connected input |
| Required | `negative` | `STRING` | Connected input |
| Optional | `name_opt` | `STRING` | Connected input |
| Output 1 | `ZIPPED_PROMPT` | `ZIPPED_PROMPT` | — |

<a name="node-43"></a>

### Apply Regional IPAdapters (Inspire)

Workflow ID `ApplyRegionalIPAdapters //Inspire` · Menu `InspirePack/Regional`

![Apply Regional IPAdapters (Inspire) · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter_pipe` | `IPADAPTER_PIPE` | — |
| Required | `regional_ipadapter1` | `REGIONAL_IPADAPTER` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-44"></a>

### Color Mask To Depth Mask (Inspire)

Workflow ID `ColorMaskToDepthMask //Inspire` · Menu `InspirePack/Regional`

![Color Mask To Depth Mask (Inspire) · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_mask` | `IMAGE` | Image batch |
| Required | `spec` | `STRING` | Text |
| Required | `base_value` | `FLOAT` | 0.0 to 1.0 |
| Required | `dilation` | `INT` | -512 to 512 |
| Required | `flatten_method` | `COMBO` | Dropdown |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-45"></a>

### Regional CFG (Inspire)

Workflow ID `RegionalCFG //Inspire` · Menu `InspirePack/Regional`

![Regional CFG (Inspire) · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `mask` | `MASK` | Mask |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-46"></a>

### Regional Conditioning By Color Mask (Inspire)

Workflow ID `RegionalConditioningColorMask //Inspire` · Menu `InspirePack/Regional`

![Regional Conditioning By Color Mask (Inspire) · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `color_mask` | `IMAGE` | Image batch |
| Required | `mask_color` | `STRING` | Text |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `set_cond_area` | `COMBO` | Dropdown |
| Required | `prompt` | `STRING` | Text |
| Optional | `dilation` | `INT` | -512 to 512 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-47"></a>

### Regional Conditioning Simple (Inspire)

Workflow ID `RegionalConditioningSimple //Inspire` · Menu `InspirePack/Regional`

![Regional Conditioning Simple (Inspire) · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `mask` | `MASK` | Mask |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `set_cond_area` | `COMBO` | Dropdown |
| Required | `prompt` | `STRING` | Text |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-48"></a>

### Regional IPAdapter By Color Mask (Inspire)

Workflow ID `RegionalIPAdapterColorMask //Inspire` · Menu `InspirePack/Regional`

![Regional IPAdapter By Color Mask (Inspire) · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_mask` | `IMAGE` | Image batch |
| Required | `mask_color` | `STRING` | Text |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `noise` | `FLOAT` | 0.0 to 1.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `unfold_batch` | `BOOLEAN` | Boolean |
| Optional | `faceid_v2` | `BOOLEAN` | Boolean |
| Optional | `weight_v2` | `FLOAT` | -1 to 3 |
| Optional | `combine_embeds` | `COMBO` | Dropdown |
| Optional | `neg_image` | `IMAGE` | Image batch |
| Output 1 | `REGIONAL_IPADAPTER` | `REGIONAL_IPADAPTER` | — |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-49"></a>

### Regional IPAdapter Encoded By Color Mask (Inspire)

Workflow ID `RegionalIPAdapterEncodedColorMask //Inspire` · Menu `InspirePack/Regional`

![Regional IPAdapter Encoded By Color Mask (Inspire) · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_mask` | `IMAGE` | Image batch |
| Required | `mask_color` | `STRING` | Text |
| Required | `embeds` | `EMBEDS` | — |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `unfold_batch` | `BOOLEAN` | Boolean |
| Optional | `neg_embeds` | `EMBEDS` | — |
| Output 1 | `REGIONAL_IPADAPTER` | `REGIONAL_IPADAPTER` | — |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-50"></a>

### Regional IPAdapter Encoded Mask (Inspire)

Workflow ID `RegionalIPAdapterEncodedMask //Inspire` · Menu `InspirePack/Regional`

![Regional IPAdapter Encoded Mask (Inspire) · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `embeds` | `EMBEDS` | — |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `unfold_batch` | `BOOLEAN` | Boolean |
| Optional | `neg_embeds` | `EMBEDS` | — |
| Output 1 | `REGIONAL_IPADAPTER` | `REGIONAL_IPADAPTER` | — |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
