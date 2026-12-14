# ComfyUI-Inspire-Pack · 接线图册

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

```mermaid
flowchart LR
    N["Shared Diffusion Model Loader (Inspire)"]
    A["model_name · COMBO<br/>weight_dtype · COMBO<br/>key_opt · STRING<br/>mode · COMBO"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>cache key · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Shared Text Encoder Loader (Inspire)"]
    A["model_name1 · COMBO<br/>model_name2 · COMBO<br/>model_name3 · COMBO<br/>type · COMBO<br/>另有 2 项"] -->|必填| N
    B["device · COMBO"] -->|可选| N
    N -->|输出| Z["clip · CLIP<br/>cache key · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Show Cached Info (Inspire)"]
    A["cache_info · STRING<br/>key · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cache_info` | `STRING` | 文本 |
| 必填 | `key` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-14"></a>

### Stable Cascade Checkpoint Loader (Inspire)

工作流标识 `StableCascade_CheckpointLoader //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Stable Cascade Checkpoint Loader (Inspire)"]
    A["stage_b · COMBO<br/>key_opt_b · STRING<br/>stage_c · COMBO<br/>key_opt_c · STRING<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["b_model · MODEL<br/>b_vae · VAE<br/>c_model · MODEL<br/>c_vae · VAE<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["MediaPipeFaceMesh Detector Provider"]
    A["max_faces · INT<br/>face · BOOLEAN<br/>mouth · BOOLEAN<br/>left_eyebrow · BOOLEAN<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["BBOX_DETECTOR<br/>SEGM_DETECTOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Drop Items (Inspire)"]
    A["item_list · ITEM_LIST"] -->|必填| N
    N -->|输出| Z["ITEM_LIST · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `item_list` | `ITEM_LIST` | — |
| 输出 1 | `ITEM_LIST` | `*` | 通配类型 |

<a name="node-17"></a>

### Float Range (Inspire)

工作流标识 `FloatRange //Inspire`　·　菜单 `InspirePack/List`

```mermaid
flowchart LR
    N["Float Range (Inspire)"]
    A["start · FLOAT<br/>stop · FLOAT<br/>step · FLOAT<br/>limit · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Foreach List  (Inspire)"]
    A["flow_control · FOREACH_LIST_CONTROL<br/>remained_list · ITEM_LIST<br/>intermediate_output · *"] -->|必填| N
    N -->|输出| Z["result · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `flow_control` | `FOREACH_LIST_CONTROL` | — |
| 必填 | `remained_list` | `ITEM_LIST` | — |
| 必填 | `intermediate_output` | `*` | 通配类型 |
| 输出 1 | `result` | `*` | 通配类型 |

<a name="node-19"></a>

### Worklist To Item List (Inspire)

工作流标识 `WorklistToItemList //Inspire`　·　菜单 `InspirePack/List`

```mermaid
flowchart LR
    N["Worklist To Item List (Inspire)"]
    A["item · *"] -->|必填| N
    N -->|输出| Z["item_list · ITEM_LIST"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `item` | `*` | 通配类型 |
| 输出 1 | `item_list` | `ITEM_LIST` | — |

<a name="node-20"></a>

### ▶Foreach List (Inspire)

工作流标识 `ForeachListBegin //Inspire`　·　菜单 `InspirePack/List`

```mermaid
flowchart LR
    N["Foreach List (Inspire)"]
    A["item_list · ITEM_LIST"] -->|必填| N
    B["initial_input · *"] -->|可选| N
    N -->|输出| Z["flow_control · FOREACH_LIST_CONTROL<br/>remained_list · ITEM_LIST<br/>item · *<br/>intermediate_output · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `item_list` | `ITEM_LIST` | — |
| 可选 | `initial_input` | `*` | 通配类型 |
| 输出 1 | `flow_control` | `FOREACH_LIST_CONTROL` | — |
| 输出 2 | `remained_list` | `ITEM_LIST` | — |
| 输出 3 | `item` | `*` | 通配类型 |
| 输出 4 | `intermediate_output` | `*` | 通配类型 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
