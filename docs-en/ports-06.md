# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Regional IPAdapter Mask (Inspire)](#node-51) | `RegionalIPAdapterMask //Inspire` | 8 / 4 | `REGIONAL_IPADAPTER` |
| [Regional Prompt By Color Mask (Inspire)](#node-52) | `RegionalPromptColorMask //Inspire` | 9 / 4 | `REGIONAL_PROMPTS` · `MASK` |
| [Regional Prompt Simple (Inspire)](#node-53) | `RegionalPromptSimple //Inspire` | 8 / 4 | `REGIONAL_PROMPTS` |
| [Regional Seed Explorer By Color Mask (Inspire)](#node-54) | `RegionalSeedExplorerColorMask //Inspire` | 8 / 1 | `NOISE_IMAGE` · `MASK` |
| [Regional Seed Explorer By Mask (Inspire)](#node-55) | `RegionalSeedExplorerMask //Inspire` | 7 / 1 | `NOISE_IMAGE` |
| [AnimeLineArt Preprocessor Provider (SEGS)](#node-56) | `AnimeLineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [Canny Preprocessor Provider (SEGS)](#node-57) | `Canny_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [Color Preprocessor Provider (SEGS)](#node-58) | `Color_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [DWPreprocessor Provider (SEGS)](#node-59) | `DWPreprocessor_Provider_for_SEGS //Inspire` | 6 / 0 | `SEGS_PREPROCESSOR` |
| [Fake Scribble Preprocessor Provider (SEGS)](#node-60) | `FakeScribblePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |

<a name="node-51"></a>

### Regional IPAdapter Mask (Inspire)

Workflow ID `RegionalIPAdapterMask //Inspire` · Menu `InspirePack/Regional`

![Regional IPAdapter Mask (Inspire) · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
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

<a name="node-52"></a>

### Regional Prompt By Color Mask (Inspire)

Workflow ID `RegionalPromptColorMask //Inspire` · Menu `InspirePack/Regional`

![Regional Prompt By Color Mask (Inspire) · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `basic_pipe` | `BASIC_PIPE` | — |
| Required | `color_mask` | `IMAGE` | Image batch |
| Required | `mask_color` | `STRING` | Text |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `wildcard_prompt` | `STRING` | Text |
| Required | `controlnet_in_pipe` | `BOOLEAN` | Boolean |
| Required | `sigma_factor` | `FLOAT` | 0.0 to 10.0 |
| Optional | `variation_seed` | `INT` | Integer |
| Optional | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Output 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-53"></a>

### Regional Prompt Simple (Inspire)

Workflow ID `RegionalPromptSimple //Inspire` · Menu `InspirePack/Regional`

![Regional Prompt Simple (Inspire) · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `basic_pipe` | `BASIC_PIPE` | — |
| Required | `mask` | `MASK` | Mask |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `wildcard_prompt` | `STRING` | Text |
| Required | `controlnet_in_pipe` | `BOOLEAN` | Boolean |
| Required | `sigma_factor` | `FLOAT` | 0.0 to 10.0 |
| Optional | `variation_seed` | `INT` | Integer |
| Optional | `variation_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Optional | `scheduler_func_opt` | `SCHEDULER_FUNC` | — |
| Output 1 | `REGIONAL_PROMPTS` | `REGIONAL_PROMPTS` | — |

<a name="node-54"></a>

### Regional Seed Explorer By Color Mask (Inspire)

Workflow ID `RegionalSeedExplorerColorMask //Inspire` · Menu `InspirePack/Regional`

![Regional Seed Explorer By Color Mask (Inspire) · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_mask` | `IMAGE` | Image batch |
| Required | `mask_color` | `STRING` | Text |
| Required | `noise` | `NOISE_IMAGE` | — |
| Required | `seed_prompt` | `STRING` | Text |
| Required | `enable_additional` | `BOOLEAN` | Boolean |
| Required | `additional_seed` | `INT` | Integer |
| Required | `additional_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Output 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-55"></a>

### Regional Seed Explorer By Mask (Inspire)

Workflow ID `RegionalSeedExplorerMask //Inspire` · Menu `InspirePack/Regional`

![Regional Seed Explorer By Mask (Inspire) · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `noise` | `NOISE_IMAGE` | — |
| Required | `seed_prompt` | `STRING` | Text |
| Required | `enable_additional` | `BOOLEAN` | Boolean |
| Required | `additional_seed` | `INT` | Integer |
| Required | `additional_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `noise_mode` | `COMBO` | Dropdown |
| Optional | `variation_method` | `COMBO` | Dropdown |
| Output 1 | `NOISE_IMAGE` | `NOISE_IMAGE` | — |

<a name="node-56"></a>

### AnimeLineArt Preprocessor Provider (SEGS)

Workflow ID `AnimeLineArt_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![AnimeLineArt Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-57"></a>

### Canny Preprocessor Provider (SEGS)

Workflow ID `Canny_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![Canny Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `low_threshold` | `FLOAT` | 0.01 to 0.99 |
| Required | `high_threshold` | `FLOAT` | 0.01 to 0.99 |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-58"></a>

### Color Preprocessor Provider (SEGS)

Workflow ID `Color_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![Color Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-59"></a>

### DWPreprocessor Provider (SEGS)

Workflow ID `DWPreprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![DWPreprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `detect_hand` | `BOOLEAN` | Boolean |
| Required | `detect_body` | `BOOLEAN` | Boolean |
| Required | `detect_face` | `BOOLEAN` | Boolean |
| Required | `resolution_upscale_by` | `FLOAT` | 0.5 to 100 |
| Required | `bbox_detector` | `COMBO` | Dropdown |
| Required | `pose_estimator` | `COMBO` | Dropdown |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-60"></a>

### Fake Scribble Preprocessor Provider (SEGS)

Workflow ID `FakeScribblePreprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![Fake Scribble Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `safe` | `BOOLEAN` | Boolean |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
