# Inspire Pack · 接线图册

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

![RandomNoise (inspire) · 接线图](art/node-091.svg)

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

![KSampler Advanced Progress (Inspire) · 接线图](art/node-092.svg)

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

![KSampler Progress (Inspire) · 接线图](art/node-093.svg)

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

![Conditioning Stretch (Inspire) · 接线图](art/node-094.svg)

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

![Conditioning Upscale (Inspire) · 接线图](art/node-095.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `scalar` | `INT` | 1 ～ 100 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-96"></a>

### Load Image (Inspire)

工作流标识 `LoadImage //Inspire`　·　菜单 `InspirePack/image`

![Load Image (Inspire) · 接线图](art/node-096.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `image_data` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-97"></a>

### IPAdapter Model Helper (Inspire)

工作流标识 `IPAdapterModelHelper //Inspire`　·　菜单 `InspirePack/models`

![IPAdapter Model Helper (Inspire) · 接线图](art/node-097.svg)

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

![Load Image Batch From Dir (Inspire) · 接线图](art/node-098.svg)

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

![Load Image List From Dir (Inspire) · 接线图](art/node-099.svg)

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

![Scheduled CFGGuider (Inspire) · 接线图](art/node-100.svg)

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
