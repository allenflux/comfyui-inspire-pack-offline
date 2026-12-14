# Inspire Pack · 接线图册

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

![Remove ControlNet (RegionalPrompts) (Inspire) · 接线图](art/node-081.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `regional_prompts` | `REGIONAL_PROMPTS` | — |
| 输出 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |

<a name="node-82"></a>

### RGB Hex To HSV (Inspire)

工作流标识 `RGB_HexToHSV //Inspire`　·　菜单 `InspirePack/Util`

![RGB Hex To HSV (Inspire) · 接线图](art/node-082.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `rgb_hex` | `STRING` | 文本 |
| 输出 1 | `hue` | `FLOAT` | 浮点数 |
| 输出 2 | `saturation` | `FLOAT` | 浮点数 |
| 输出 3 | `value` | `FLOAT` | 浮点数 |

<a name="node-83"></a>

### Select Nth Mask (Inspire)

工作流标识 `SelectNthMask //Inspire`　·　菜单 `InspirePack/Util`

![Select Nth Mask (Inspire) · 接线图](art/node-083.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `idx` | `INT` | 整数 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-84"></a>

### ToIPAdapterPipe (Inspire)

工作流标识 `ToIPAdapterPipe //Inspire`　·　菜单 `InspirePack/Util`

![ToIPAdapterPipe (Inspire) · 接线图](art/node-084.svg)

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

![Concat Conditionings with Multiplier (Inspire) · 接线图](art/node-085.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning1` | `CONDITIONING` | 条件数据 |
| 可选 | `multiplier1` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-86"></a>

### HyperTile (Inspire)

工作流标识 `HyperTile //Inspire`　·　菜单 `InspirePack/__for_testing`

![HyperTile (Inspire) · 接线图](art/node-086.svg)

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

![KSampler (inspire) · 接线图](art/node-087.svg)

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

![KSampler (pipe) (inspire) · 接线图](art/node-088.svg)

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

![KSamplerAdvanced (inspire) · 接线图](art/node-089.svg)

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

![KSamplerAdvanced (pipe) (inspire) · 接线图](art/node-090.svg)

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
