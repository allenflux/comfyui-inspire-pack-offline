# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-08.md) · [Next](ports-10.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `RemoveControlNetFromRegionalPrompts //Inspire` · Menu `InspirePack/Util`

![Remove ControlNet (RegionalPrompts) (Inspire) · wiring diagram](../docs-cn/art/node-081.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `regional_prompts` | `REGIONAL_PROMPTS` | — |
| Output 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |

<a name="node-82"></a>

### RGB Hex To HSV (Inspire)

Workflow ID `RGB_HexToHSV //Inspire` · Menu `InspirePack/Util`

![RGB Hex To HSV (Inspire) · wiring diagram](../docs-cn/art/node-082.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `rgb_hex` | `STRING` | Text |
| Output 1 | `hue` | `FLOAT` | Float |
| Output 2 | `saturation` | `FLOAT` | Float |
| Output 3 | `value` | `FLOAT` | Float |

<a name="node-83"></a>

### Select Nth Mask (Inspire)

Workflow ID `SelectNthMask //Inspire` · Menu `InspirePack/Util`

![Select Nth Mask (Inspire) · wiring diagram](../docs-cn/art/node-083.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Required | `idx` | `INT` | Integer |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-84"></a>

### ToIPAdapterPipe (Inspire)

Workflow ID `ToIPAdapterPipe //Inspire` · Menu `InspirePack/Util`

![ToIPAdapterPipe (Inspire) · wiring diagram](../docs-cn/art/node-084.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Optional | `insightface` | `INSIGHTFACE` | — |
| Output 1 | `IPADAPTER_PIPE` | `IPADAPTER_PIPE` | — |

<a name="node-85"></a>

### Concat Conditionings with Multiplier (Inspire)

Workflow ID `ConcatConditioningsWithMultiplier //Inspire` · Menu `InspirePack/__for_testing`

![Concat Conditionings with Multiplier (Inspire) · wiring diagram](../docs-cn/art/node-085.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning1` | `CONDITIONING` | Conditioning |
| Optional | `multiplier1` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-86"></a>

### HyperTile (Inspire)

Workflow ID `HyperTile //Inspire` · Menu `InspirePack/__for_testing`

![HyperTile (Inspire) · wiring diagram](../docs-cn/art/node-086.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `tile_size` | `INT` | 1 to 2048 |
| Required | `swap_size` | `INT` | 1 to 128 |
| Required | `max_depth` | `INT` | 0 to 10 |
| Required | `scale_depth` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-87"></a>

### KSampler (inspire)

Workflow ID `KSampler //Inspire` · Menu `InspirePack/a1111_compat`

![KSampler (inspire) · wiring diagram](../docs-cn/art/node-087.svg)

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
| Required | `batch_seed_mode` | `COMBO` | Dropdown |
| Required | `variation_seed` | `INT` | Integer |
| Required | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Optional | `internal_seed` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-88"></a>

### KSampler \[pipe\] (inspire)

Workflow ID `KSamplerPipe //Inspire` · Menu `InspirePack/a1111_compat`

![KSampler (pipe) (inspire) · wiring diagram](../docs-cn/art/node-088.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `basic_pipe` | `BASIC_PIPE` | — |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Required | `batch_seed_mode` | `COMBO` | Dropdown |
| Required | `variation_seed` | `INT` | Integer |
| Required | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Optional | `internal_seed` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `VAE` | `VAE` | VAE |

<a name="node-89"></a>

### KSamplerAdvanced (inspire)

Workflow ID `KSamplerAdvanced //Inspire` · Menu `InspirePack/a1111_compat`

![KSamplerAdvanced (inspire) · wiring diagram](../docs-cn/art/node-089.svg)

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
| Required | `batch_seed_mode` | `COMBO` | Dropdown |
| Required | `variation_seed` | `INT` | Integer |
| Required | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Optional | `noise_opt` | `NOISE_IMAGE` | — |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Optional | `internal_seed` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-90"></a>

### KSamplerAdvanced \[pipe\] (inspire)

Workflow ID `KSamplerAdvancedPipe //Inspire` · Menu `InspirePack/a1111_compat`

![KSamplerAdvanced (pipe) (inspire) · wiring diagram](../docs-cn/art/node-090.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `basic_pipe` | `BASIC_PIPE` | — |
| Required | `add_noise` | `BOOLEAN` | Boolean |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `end_at_step` | `INT` | 0 to 10000 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Required | `return_with_leftover_noise` | `BOOLEAN` | Boolean |
| Required | `batch_seed_mode` | `COMBO` | Dropdown |
| Required | `variation_seed` | `INT` | Integer |
| Required | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `noise_opt` | `NOISE_IMAGE` | — |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Optional | `internal_seed` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `VAE` | `VAE` | VAE |

[Node index](nodes.md) · [Previous](ports-08.md) · [Next](ports-10.md)
