# Inspire Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [HED Preprocessor Provider (SEGS)](#node-61) | `HEDPreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Inpaint Preprocessor Provider (SEGS)](#node-62) | `InpaintPreprocessor_Provider_for_SEGS //Inspire` | 0 / 1 | `SEGS_PREPROCESSOR` |
| [LeReS Depth Map Preprocessor Provider (SEGS)](#node-63) | `LeRes_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 1 | `SEGS_PREPROCESSOR` |
| [LineArt Preprocessor Provider (SEGS)](#node-64) | `LineArt_Preprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |
| [Manga2Anime LineArt Preprocessor Provider (SEGS)](#node-65) | `Manga2Anime_LineArt_Preprocessor_Provider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [MediaPipe FaceMesh Preprocessor Provider (SEGS)](#node-66) | `MediaPipe_FaceMesh_Preprocessor_Provider_for_SEGS //Inspire` | 3 / 0 | `SEGS_PREPROCESSOR` |
| [MeshGraphormer Depth Map Preprocessor Provider (SEGS)](#node-67) | `MeshGraphormerDepthMapPreprocessorProvider_for_SEGS //Inspire` | 0 / 0 | `SEGS_PREPROCESSOR` |
| [MiDaS Depth Map Preprocessor Provider (SEGS)](#node-68) | `MiDaS_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` | 2 / 0 | `SEGS_PREPROCESSOR` |
| [OpenPose Preprocessor Provider (SEGS)](#node-69) | `OpenPose_Preprocessor_Provider_for_SEGS //Inspire` | 4 / 0 | `SEGS_PREPROCESSOR` |
| [Tile Preprocessor Provider (SEGS)](#node-70) | `TilePreprocessor_Provider_for_SEGS //Inspire` | 1 / 0 | `SEGS_PREPROCESSOR` |

<a name="node-61"></a>

### HED Preprocessor Provider (SEGS)

工作流标识 `HEDPreprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![HED Preprocessor Provider (SEGS) · 接线图](art/node-061.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `safe` | `BOOLEAN` | 布尔值 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-62"></a>

### Inpaint Preprocessor Provider (SEGS)

工作流标识 `InpaintPreprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![Inpaint Preprocessor Provider (SEGS) · 接线图](art/node-062.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `black_pixel_for_xinsir_cn` | `BOOLEAN` | 布尔值 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-63"></a>

### LeReS Depth Map Preprocessor Provider (SEGS)

工作流标识 `LeRes_DepthMap_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![LeReS Depth Map Preprocessor Provider (SEGS) · 接线图](art/node-063.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `rm_nearest` | `FLOAT` | 0.0 ～ 100 |
| 必填 | `rm_background` | `FLOAT` | 0.0 ～ 100 |
| 可选 | `boost` | `BOOLEAN` | 布尔值 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-64"></a>

### LineArt Preprocessor Provider (SEGS)

工作流标识 `LineArt_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![LineArt Preprocessor Provider (SEGS) · 接线图](art/node-064.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `coarse` | `BOOLEAN` | 布尔值 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-65"></a>

### Manga2Anime LineArt Preprocessor Provider (SEGS)

工作流标识 `Manga2Anime_LineArt_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![Manga2Anime LineArt Preprocessor Provider (SEGS) · 接线图](art/node-065.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-66"></a>

### MediaPipe FaceMesh Preprocessor Provider (SEGS)

工作流标识 `MediaPipe_FaceMesh_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![MediaPipe FaceMesh Preprocessor Provider (SEGS) · 接线图](art/node-066.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `max_faces` | `INT` | 1 ～ 50 |
| 必填 | `min_confidence` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `resolution_upscale_by` | `FLOAT` | 0.5 ～ 100 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-67"></a>

### MeshGraphormer Depth Map Preprocessor Provider (SEGS)

工作流标识 `MeshGraphormerDepthMapPreprocessorProvider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![MeshGraphormer Depth Map Preprocessor Provider (SEGS) · 接线图](art/node-067.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-68"></a>

### MiDaS Depth Map Preprocessor Provider (SEGS)

工作流标识 `MiDaS_DepthMap_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![MiDaS Depth Map Preprocessor Provider (SEGS) · 接线图](art/node-068.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 0.0 ～ 15.707963267948966 |
| 必填 | `bg_threshold` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-69"></a>

### OpenPose Preprocessor Provider (SEGS)

工作流标识 `OpenPose_Preprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![OpenPose Preprocessor Provider (SEGS) · 接线图](art/node-069.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `detect_hand` | `BOOLEAN` | 布尔值 |
| 必填 | `detect_body` | `BOOLEAN` | 布尔值 |
| 必填 | `detect_face` | `BOOLEAN` | 布尔值 |
| 必填 | `resolution_upscale_by` | `FLOAT` | 0.5 ～ 100 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-70"></a>

### Tile Preprocessor Provider (SEGS)

工作流标识 `TilePreprocessor_Provider_for_SEGS //Inspire`　·　菜单 `InspirePack/SEGS/ControlNet`

![Tile Preprocessor Provider (SEGS) · 接线图](art/node-070.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pyrUp_iters` | `INT` | 1 ～ 10 |
| 输出 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
