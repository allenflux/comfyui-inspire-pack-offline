# Inspire Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `WildcardEncode //Inspire`　·　菜单 `InspirePack/Prompt`

![Wildcard Encode (Inspire) · 接线图](art/node-041.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `token_normalization` | `COMBO` | 下拉选项 |
| 必填 | `weight_interpretation` | `COMBO` | 下拉选项 |
| 必填 | `wildcard_text` | `STRING` | 文本 |
| 必填 | `populated_text` | `STRING` | 文本 |
| 必填 | `mode` | `COMBO` | `populate` / `fixed` / `reproduce` |
| 必填 | `Select to add LoRA` | `COMBO` | 下拉选项 |
| 必填 | `Select to add Wildcard` | `COMBO` | 下拉选项 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `clip` | `CLIP` | 文本编码器 |
| 输出 3 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 4 | `populated_text` | `STRING` | 文本 |

<a name="node-42"></a>

### Zip Prompt (Inspire)

工作流标识 `ZipPrompt //Inspire`　·　菜单 `InspirePack/Prompt`

![Zip Prompt (Inspire) · 接线图](art/node-042.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `STRING` | 接线输入 |
| 必填 | `negative` | `STRING` | 接线输入 |
| 可选 | `name_opt` | `STRING` | 接线输入 |
| 输出 1 | `ZIPPED_PROMPT` | `ZIPPED_PROMPT` | — |

<a name="node-43"></a>

### Apply Regional IPAdapters (Inspire)

工作流标识 `ApplyRegionalIPAdapters //Inspire`　·　菜单 `InspirePack/Regional`

![Apply Regional IPAdapters (Inspire) · 接线图](art/node-043.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter_pipe` | `IPADAPTER_PIPE` | — |
| 必填 | `regional_ipadapter1` | `REGIONAL_IPADAPTER` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-44"></a>

### Color Mask To Depth Mask (Inspire)

工作流标识 `ColorMaskToDepthMask //Inspire`　·　菜单 `InspirePack/Regional`

![Color Mask To Depth Mask (Inspire) · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_mask` | `IMAGE` | 图像批次 |
| 必填 | `spec` | `STRING` | 文本 |
| 必填 | `base_value` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `dilation` | `INT` | -512 ～ 512 |
| 必填 | `flatten_method` | `COMBO` | 下拉选项 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-45"></a>

### Regional CFG (Inspire)

工作流标识 `RegionalCFG //Inspire`　·　菜单 `InspirePack/Regional`

![Regional CFG (Inspire) · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-46"></a>

### Regional Conditioning By Color Mask (Inspire)

工作流标识 `RegionalConditioningColorMask //Inspire`　·　菜单 `InspirePack/Regional`

![Regional Conditioning By Color Mask (Inspire) · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `color_mask` | `IMAGE` | 图像批次 |
| 必填 | `mask_color` | `STRING` | 文本 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `set_cond_area` | `COMBO` | 下拉选项 |
| 必填 | `prompt` | `STRING` | 文本 |
| 可选 | `dilation` | `INT` | -512 ～ 512 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-47"></a>

### Regional Conditioning Simple (Inspire)

工作流标识 `RegionalConditioningSimple //Inspire`　·　菜单 `InspirePack/Regional`

![Regional Conditioning Simple (Inspire) · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `set_cond_area` | `COMBO` | 下拉选项 |
| 必填 | `prompt` | `STRING` | 文本 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-48"></a>

### Regional IPAdapter By Color Mask (Inspire)

工作流标识 `RegionalIPAdapterColorMask //Inspire`　·　菜单 `InspirePack/Regional`

![Regional IPAdapter By Color Mask (Inspire) · 接线图](art/node-048.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_mask` | `IMAGE` | 图像批次 |
| 必填 | `mask_color` | `STRING` | 文本 |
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
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-49"></a>

### Regional IPAdapter Encoded By Color Mask (Inspire)

工作流标识 `RegionalIPAdapterEncodedColorMask //Inspire`　·　菜单 `InspirePack/Regional`

![Regional IPAdapter Encoded By Color Mask (Inspire) · 接线图](art/node-049.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_mask` | `IMAGE` | 图像批次 |
| 必填 | `mask_color` | `STRING` | 文本 |
| 必填 | `embeds` | `EMBEDS` | — |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `unfold_batch` | `BOOLEAN` | 布尔值 |
| 可选 | `neg_embeds` | `EMBEDS` | — |
| 输出 1 | `REGIONAL_IPADAPTER` | `REGIONAL_IPADAPTER` | — |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-50"></a>

### Regional IPAdapter Encoded Mask (Inspire)

工作流标识 `RegionalIPAdapterEncodedMask //Inspire`　·　菜单 `InspirePack/Regional`

![Regional IPAdapter Encoded Mask (Inspire) · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `embeds` | `EMBEDS` | — |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `unfold_batch` | `BOOLEAN` | 布尔值 |
| 可选 | `neg_embeds` | `EMBEDS` | — |
| 输出 1 | `REGIONAL_IPADAPTER` | `REGIONAL_IPADAPTER` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
