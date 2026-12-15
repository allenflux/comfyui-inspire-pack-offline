# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-09.md) · [Next](ports-11.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `RandomNoise //Inspire` · Menu `InspirePack/a1111_compat`

![RandomNoise (inspire) · wiring diagram](../docs-cn/art/node-091.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `noise_seed` | `INT` | Integer |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Required | `batch_seed_mode` | `COMBO` | Dropdown |
| Required | `variation_seed` | `INT` | Integer |
| Required | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Optional | `internal_seed` | `INT` | Integer |
| Output 1 | `NOISE` | `NOISE` | — |

<a name="node-92"></a>

### KSampler Advanced Progress (Inspire)

Workflow ID `KSamplerAdvancedProgress //Inspire` · Menu `InspirePack/analysis`

![KSampler Advanced Progress (Inspire) · wiring diagram](../docs-cn/art/node-092.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `add_noise` | `BOOLEAN` | Boolean |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `end_at_step` | `INT` | 0 to 10000 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Required | `return_with_leftover_noise` | `BOOLEAN` | Boolean |
| Required | `interval` | `INT` | 1 to 10000 |
| Required | `omit_start_latent` | `BOOLEAN` | Boolean |
| Required | `omit_final_latent` | `BOOLEAN` | Boolean |
| Optional | `prev_progress_latent_opt` | `LATENT` | Latent samples |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `progress_latent` | `LATENT` | Latent samples |

<a name="node-93"></a>

### KSampler Progress (Inspire)

Workflow ID `KSamplerProgress //Inspire` · Menu `InspirePack/analysis`

![KSampler Progress (Inspire) · wiring diagram](../docs-cn/art/node-093.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Required | `interval` | `INT` | 1 to 10000 |
| Required | `omit_start_latent` | `BOOLEAN` | Boolean |
| Required | `omit_final_latent` | `BOOLEAN` | Boolean |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `progress_latent` | `LATENT` | Latent samples |

<a name="node-94"></a>

### Conditioning Stretch (Inspire)

Workflow ID `ConditioningStretch //Inspire` · Menu `InspirePack/conditioning`

![Conditioning Stretch (Inspire) · wiring diagram](../docs-cn/art/node-094.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `resolutionX` | `INT` | 64 to 16384 |
| Required | `resolutionY` | `INT` | 64 to 16384 |
| Required | `newWidth` | `INT` | 64 to 16384 |
| Required | `newHeight` | `INT` | 64 to 16384 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-95"></a>

### Conditioning Upscale (Inspire)

Workflow ID `ConditioningUpscale //Inspire` · Menu `InspirePack/conditioning`

![Conditioning Upscale (Inspire) · wiring diagram](../docs-cn/art/node-095.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `scalar` | `INT` | 1 to 100 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-96"></a>

### Load Image (Inspire)

Workflow ID `LoadImage //Inspire` · Menu `InspirePack/image`

![Load Image (Inspire) · wiring diagram](../docs-cn/art/node-096.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Required | `image_data` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-97"></a>

### IPAdapter Model Helper (Inspire)

Workflow ID `IPAdapterModelHelper //Inspire` · Menu `InspirePack/models`

![IPAdapter Model Helper (Inspire) · wiring diagram](../docs-cn/art/node-097.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `lora_strength_model` | `FLOAT` | -20.0 to 20.0 |
| Required | `lora_strength_clip` | `FLOAT` | -20.0 to 20.0 |
| Required | `insightface_provider` | `COMBO` | Dropdown |
| Required | `cache_mode` | `COMBO` | Dropdown |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `insightface_model_name` | `COMBO` | Dropdown |
| Output 1 | `IPADAPTER_PIPE` | `IPADAPTER_PIPE` | — |
| Output 2 | `IPADAPTER` | `IPADAPTER` | — |
| Output 3 | `CLIP_VISION` | `CLIP_VISION` | — |
| Output 4 | `INSIGHTFACE` | `INSIGHTFACE` | — |
| Output 5 | `MODEL` | `MODEL` | Diffusion model |
| Output 6 | `CLIP` | `CLIP` | Text encoder |
| Output 7 | `insightface_cache_key` | `STRING` | Text |
| Output 8 | `clip_vision_cache_key` | `STRING` | Text |

<a name="node-98"></a>

### Load Image Batch From Dir (Inspire)

Workflow ID `LoadImagesFromDir //Inspire` · Menu `image`

![Load Image Batch From Dir (Inspire) · wiring diagram](../docs-cn/art/node-098.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `directory` | `STRING` | Text |
| Optional | `image_load_cap` | `INT` | Integer |
| Optional | `start_index` | `INT` | Integer |
| Optional | `load_always` | `BOOLEAN` | Boolean |
| Optional | `sort_method` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `INT` | `INT` | Integer |

<a name="node-99"></a>

### Load Image List From Dir (Inspire)

Workflow ID `LoadImageListFromDir //Inspire` · Menu `image`

![Load Image List From Dir (Inspire) · wiring diagram](../docs-cn/art/node-099.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `directory` | `STRING` | Text |
| Optional | `image_load_cap` | `INT` | Integer |
| Optional | `start_index` | `INT` | Integer |
| Optional | `load_always` | `BOOLEAN` | Boolean |
| Optional | `sort_method` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `MASK` | `MASK` | List |
| Output 3 | `FILE PATH` | `STRING` | List |

<a name="node-100"></a>

### Scheduled CFGGuider (Inspire)

Workflow ID `ScheduledCFGGuider //Inspire` · Menu `sampling/custom_sampling/guiders`

![Scheduled CFGGuider (Inspire) · wiring diagram](../docs-cn/art/node-100.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `from_cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `to_cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `schedule` | `COMBO` | Dropdown |
| Output 1 | `GUIDER` | `GUIDER` | — |
| Output 2 | `SIGMAS` | `SIGMAS` | Sigma schedule |

[Node index](nodes.md) · [Previous](ports-09.md) · [Next](ports-11.md)
