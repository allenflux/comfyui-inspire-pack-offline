# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Shared Diffusion Model Loader (Inspire)](#node-11) | `LoadDiffusionModelShared //Inspire` | 4 / 0 | `MODEL` · `STRING` |
| [Shared Text Encoder Loader (Inspire)](#node-12) | `LoadTextEncoderShared //Inspire` | 6 / 1 | `CLIP` · `STRING` |
| [Show Cached Info (Inspire)](#node-13) | `ShowCachedInfo //Inspire` | 2 / 0 | Output node |
| [Stable Cascade Checkpoint Loader (Inspire)](#node-14) | `StableCascade_CheckpointLoader //Inspire` | 5 / 0 | `MODEL` · `VAE` · `CLIP_VISION` … |
| [MediaPipeFaceMesh Detector Provider](#node-15) | `MediaPipeFaceMeshDetectorProvider //Inspire` | 9 / 0 | `BBOX_DETECTOR` · `SEGM_DETECTOR` |
| [Drop Items (Inspire)](#node-16) | `DropItems //Inspire` | 1 / 0 | `*` |
| [Float Range (Inspire)](#node-17) | `FloatRange //Inspire` | 5 / 0 | `FLOAT` |
| [Foreach List◀ (Inspire)](#node-18) | `ForeachListEnd //Inspire` | 3 / 0 | `*` |
| [Worklist To Item List (Inspire)](#node-19) | `WorklistToItemList //Inspire` | 1 / 0 | `ITEM_LIST` |
| [▶Foreach List (Inspire)](#node-20) | `ForeachListBegin //Inspire` | 1 / 1 | `FOREACH_LIST_CONTROL` · `ITEM_LIST` · `*` |

<a name="node-11"></a>

### Shared Diffusion Model Loader (Inspire)

Workflow ID `LoadDiffusionModelShared //Inspire` · Menu `InspirePack/Backend`

![Shared Diffusion Model Loader (Inspire) · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Required | `weight_dtype` | `COMBO` | Dropdown |
| Required | `key_opt` | `STRING` | Text |
| Required | `mode` | `COMBO` | `Auto` / `Override Cache` / `Read Only` |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `cache key` | `STRING` | Text |

<a name="node-12"></a>

### Shared Text Encoder Loader (Inspire)

Workflow ID `LoadTextEncoderShared //Inspire` · Menu `InspirePack/Backend`

![Shared Text Encoder Loader (Inspire) · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name1` | `COMBO` | Dropdown |
| Required | `model_name2` | `COMBO` | Dropdown |
| Required | `model_name3` | `COMBO` | Dropdown |
| Required | `type` | `COMBO` | Dropdown |
| Required | `key_opt` | `STRING` | Text |
| Required | `mode` | `COMBO` | `Auto` / `Override Cache` / `Read Only` |
| Optional | `device` | `COMBO` | `default` / `cpu` |
| Output 1 | `clip` | `CLIP` | Text encoder |
| Output 2 | `cache key` | `STRING` | Text |

<a name="node-13"></a>

### Show Cached Info (Inspire)

Workflow ID `ShowCachedInfo //Inspire` · Menu `InspirePack/Backend`

![Show Cached Info (Inspire) · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cache_info` | `STRING` | Text |
| Required | `key` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-14"></a>

### Stable Cascade Checkpoint Loader (Inspire)

Workflow ID `StableCascade_CheckpointLoader //Inspire` · Menu `InspirePack/Backend`

![Stable Cascade Checkpoint Loader (Inspire) · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `stage_b` | `COMBO` | Dropdown |
| Required | `key_opt_b` | `STRING` | Text |
| Required | `stage_c` | `COMBO` | Dropdown |
| Required | `key_opt_c` | `STRING` | Text |
| Required | `cache_mode` | `COMBO` | Dropdown |
| Output 1 | `b_model` | `MODEL` | Diffusion model |
| Output 2 | `b_vae` | `VAE` | VAE |
| Output 3 | `c_model` | `MODEL` | Diffusion model |
| Output 4 | `c_vae` | `VAE` | VAE |
| Output 5 | `c_clip_vision` | `CLIP_VISION` | — |
| Output 6 | `clip` | `CLIP` | Text encoder |
| Output 7 | `key_b` | `STRING` | Text |
| Output 8 | `key_c` | `STRING` | Text |

<a name="node-15"></a>

### MediaPipeFaceMesh Detector Provider

Workflow ID `MediaPipeFaceMeshDetectorProvider //Inspire` · Menu `InspirePack/Detector`

![MediaPipeFaceMesh Detector Provider · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `max_faces` | `INT` | 1 to 50 |
| Required | `face` | `BOOLEAN` | Boolean |
| Required | `mouth` | `BOOLEAN` | Boolean |
| Required | `left_eyebrow` | `BOOLEAN` | Boolean |
| Required | `left_eye` | `BOOLEAN` | Boolean |
| Required | `left_pupil` | `BOOLEAN` | Boolean |
| Required | `right_eyebrow` | `BOOLEAN` | Boolean |
| Required | `right_eye` | `BOOLEAN` | Boolean |
| Required | `right_pupil` | `BOOLEAN` | Boolean |
| Output 1 | `BBOX_DETECTOR` | `BBOX_DETECTOR` | — |
| Output 2 | `SEGM_DETECTOR` | `SEGM_DETECTOR` | — |

<a name="node-16"></a>

### Drop Items (Inspire)

Workflow ID `DropItems //Inspire` · Menu `InspirePack/List`

![Drop Items (Inspire) · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `item_list` | `ITEM_LIST` | — |
| Output 1 | `ITEM_LIST` | `*` | Wildcard |

<a name="node-17"></a>

### Float Range (Inspire)

Workflow ID `FloatRange //Inspire` · Menu `InspirePack/List`

![Float Range (Inspire) · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start` | `FLOAT` | -100.0 to 100.0 |
| Required | `stop` | `FLOAT` | -100.0 to 100.0 |
| Required | `step` | `FLOAT` | 0.0 to 100.0 |
| Required | `limit` | `INT` | 2 to 4096 |
| Required | `ensure_end` | `BOOLEAN` | Boolean |
| Output 1 | `FLOAT` | `FLOAT` | List |

<a name="node-18"></a>

### Foreach List◀ (Inspire)

Workflow ID `ForeachListEnd //Inspire` · Menu `InspirePack/List`

![Foreach List◀ (Inspire) · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `flow_control` | `FOREACH_LIST_CONTROL` | — |
| Required | `remained_list` | `ITEM_LIST` | — |
| Required | `intermediate_output` | `*` | Wildcard |
| Output 1 | `result` | `*` | Wildcard |

<a name="node-19"></a>

### Worklist To Item List (Inspire)

Workflow ID `WorklistToItemList //Inspire` · Menu `InspirePack/List`

![Worklist To Item List (Inspire) · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `item` | `*` | Wildcard |
| Output 1 | `item_list` | `ITEM_LIST` | — |

<a name="node-20"></a>

### ▶Foreach List (Inspire)

Workflow ID `ForeachListBegin //Inspire` · Menu `InspirePack/List`

![▶Foreach List (Inspire) · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `item_list` | `ITEM_LIST` | — |
| Optional | `initial_input` | `*` | Wildcard |
| Output 1 | `flow_control` | `FOREACH_LIST_CONTROL` | — |
| Output 2 | `remained_list` | `ITEM_LIST` | — |
| Output 3 | `item` | `*` | Wildcard |
| Output 4 | `intermediate_output` | `*` | Wildcard |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
