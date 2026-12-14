# Inspire Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Shared Diffusion Model Loader (Inspire)](#node-11) | `LoadDiffusionModelShared //Inspire` | 4 / 0 | `MODEL` · `STRING` |
| [Shared Text Encoder Loader (Inspire)](#node-12) | `LoadTextEncoderShared //Inspire` | 6 / 1 | `CLIP` · `STRING` |
| [Show Cached Info (Inspire)](#node-13) | `ShowCachedInfo //Inspire` | 2 / 0 | 执行终点 |
| [Stable Cascade Checkpoint Loader (Inspire)](#node-14) | `StableCascade_CheckpointLoader //Inspire` | 5 / 0 | `MODEL` · `VAE` · `CLIP_VISION` … |
| [MediaPipeFaceMesh Detector Provider](#node-15) | `MediaPipeFaceMeshDetectorProvider //Inspire` | 9 / 0 | `BBOX_DETECTOR` · `SEGM_DETECTOR` |
| [Drop Items (Inspire)](#node-16) | `DropItems //Inspire` | 1 / 0 | `*` |
| [Float Range (Inspire)](#node-17) | `FloatRange //Inspire` | 5 / 0 | `FLOAT` |
| [Foreach List◀ (Inspire)](#node-18) | `ForeachListEnd //Inspire` | 3 / 0 | `*` |
| [Worklist To Item List (Inspire)](#node-19) | `WorklistToItemList //Inspire` | 1 / 0 | `ITEM_LIST` |
| [▶Foreach List (Inspire)](#node-20) | `ForeachListBegin //Inspire` | 1 / 1 | `FOREACH_LIST_CONTROL` · `ITEM_LIST` · `*` |

<a name="node-11"></a>

### Shared Diffusion Model Loader (Inspire)

工作流标识 `LoadDiffusionModelShared //Inspire`　·　菜单 `InspirePack/Backend`

![Shared Diffusion Model Loader (Inspire) · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 必填 | `weight_dtype` | `COMBO` | 下拉选项 |
| 必填 | `key_opt` | `STRING` | 文本 |
| 必填 | `mode` | `COMBO` | `Auto` / `Override Cache` / `Read Only` |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `cache key` | `STRING` | 文本 |

<a name="node-12"></a>

### Shared Text Encoder Loader (Inspire)

工作流标识 `LoadTextEncoderShared //Inspire`　·　菜单 `InspirePack/Backend`

![Shared Text Encoder Loader (Inspire) · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name1` | `COMBO` | 下拉选项 |
| 必填 | `model_name2` | `COMBO` | 下拉选项 |
| 必填 | `model_name3` | `COMBO` | 下拉选项 |
| 必填 | `type` | `COMBO` | 下拉选项 |
| 必填 | `key_opt` | `STRING` | 文本 |
| 必填 | `mode` | `COMBO` | `Auto` / `Override Cache` / `Read Only` |
| 可选 | `device` | `COMBO` | `default` / `cpu` |
| 输出 1 | `clip` | `CLIP` | 文本编码器 |
| 输出 2 | `cache key` | `STRING` | 文本 |

<a name="node-13"></a>

### Show Cached Info (Inspire)

工作流标识 `ShowCachedInfo //Inspire`　·　菜单 `InspirePack/Backend`

![Show Cached Info (Inspire) · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cache_info` | `STRING` | 文本 |
| 必填 | `key` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-14"></a>

### Stable Cascade Checkpoint Loader (Inspire)

工作流标识 `StableCascade_CheckpointLoader //Inspire`　·　菜单 `InspirePack/Backend`

![Stable Cascade Checkpoint Loader (Inspire) · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `stage_b` | `COMBO` | 下拉选项 |
| 必填 | `key_opt_b` | `STRING` | 文本 |
| 必填 | `stage_c` | `COMBO` | 下拉选项 |
| 必填 | `key_opt_c` | `STRING` | 文本 |
| 必填 | `cache_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `b_model` | `MODEL` | 扩散模型 |
| 输出 2 | `b_vae` | `VAE` | 图像编解码器 |
| 输出 3 | `c_model` | `MODEL` | 扩散模型 |
| 输出 4 | `c_vae` | `VAE` | 图像编解码器 |
| 输出 5 | `c_clip_vision` | `CLIP_VISION` | — |
| 输出 6 | `clip` | `CLIP` | 文本编码器 |
| 输出 7 | `key_b` | `STRING` | 文本 |
| 输出 8 | `key_c` | `STRING` | 文本 |

<a name="node-15"></a>

### MediaPipeFaceMesh Detector Provider

工作流标识 `MediaPipeFaceMeshDetectorProvider //Inspire`　·　菜单 `InspirePack/Detector`

![MediaPipeFaceMesh Detector Provider · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `max_faces` | `INT` | 1 ～ 50 |
| 必填 | `face` | `BOOLEAN` | 布尔值 |
| 必填 | `mouth` | `BOOLEAN` | 布尔值 |
| 必填 | `left_eyebrow` | `BOOLEAN` | 布尔值 |
| 必填 | `left_eye` | `BOOLEAN` | 布尔值 |
| 必填 | `left_pupil` | `BOOLEAN` | 布尔值 |
| 必填 | `right_eyebrow` | `BOOLEAN` | 布尔值 |
| 必填 | `right_eye` | `BOOLEAN` | 布尔值 |
| 必填 | `right_pupil` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BBOX_DETECTOR` | `BBOX_DETECTOR` | — |
| 输出 2 | `SEGM_DETECTOR` | `SEGM_DETECTOR` | — |

<a name="node-16"></a>

### Drop Items (Inspire)

工作流标识 `DropItems //Inspire`　·　菜单 `InspirePack/List`

![Drop Items (Inspire) · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `item_list` | `ITEM_LIST` | — |
| 输出 1 | `ITEM_LIST` | `*` | 通配类型 |

<a name="node-17"></a>

### Float Range (Inspire)

工作流标识 `FloatRange //Inspire`　·　菜单 `InspirePack/List`

![Float Range (Inspire) · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `stop` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `step` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `limit` | `INT` | 2 ～ 4096 |
| 必填 | `ensure_end` | `BOOLEAN` | 布尔值 |
| 输出 1 | `FLOAT` | `FLOAT` | 列表 |

<a name="node-18"></a>

### Foreach List◀ (Inspire)

工作流标识 `ForeachListEnd //Inspire`　·　菜单 `InspirePack/List`

![Foreach List◀ (Inspire) · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `flow_control` | `FOREACH_LIST_CONTROL` | — |
| 必填 | `remained_list` | `ITEM_LIST` | — |
| 必填 | `intermediate_output` | `*` | 通配类型 |
| 输出 1 | `result` | `*` | 通配类型 |

<a name="node-19"></a>

### Worklist To Item List (Inspire)

工作流标识 `WorklistToItemList //Inspire`　·　菜单 `InspirePack/List`

![Worklist To Item List (Inspire) · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `item` | `*` | 通配类型 |
| 输出 1 | `item_list` | `ITEM_LIST` | — |

<a name="node-20"></a>

### ▶Foreach List (Inspire)

工作流标识 `ForeachListBegin //Inspire`　·　菜单 `InspirePack/List`

![▶Foreach List (Inspire) · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `item_list` | `ITEM_LIST` | — |
| 可选 | `initial_input` | `*` | 通配类型 |
| 输出 1 | `flow_control` | `FOREACH_LIST_CONTROL` | — |
| 输出 2 | `remained_list` | `ITEM_LIST` | — |
| 输出 3 | `item` | `*` | 通配类型 |
| 输出 4 | `intermediate_output` | `*` | 通配类型 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
