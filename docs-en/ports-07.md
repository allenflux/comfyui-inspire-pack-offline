# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `HEDPreprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![HED Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-061.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `safe` | `BOOLEAN` | Boolean |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-62"></a>

### Inpaint Preprocessor Provider (SEGS)

Workflow ID `InpaintPreprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![Inpaint Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-062.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `black_pixel_for_xinsir_cn` | `BOOLEAN` | Boolean |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-63"></a>

### LeReS Depth Map Preprocessor Provider (SEGS)

Workflow ID `LeRes_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![LeReS Depth Map Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-063.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `rm_nearest` | `FLOAT` | 0.0 to 100 |
| Required | `rm_background` | `FLOAT` | 0.0 to 100 |
| Optional | `boost` | `BOOLEAN` | Boolean |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-64"></a>

### LineArt Preprocessor Provider (SEGS)

Workflow ID `LineArt_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![LineArt Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-064.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `coarse` | `BOOLEAN` | Boolean |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-65"></a>

### Manga2Anime LineArt Preprocessor Provider (SEGS)

Workflow ID `Manga2Anime_LineArt_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![Manga2Anime LineArt Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-065.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-66"></a>

### MediaPipe FaceMesh Preprocessor Provider (SEGS)

Workflow ID `MediaPipe_FaceMesh_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![MediaPipe FaceMesh Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-066.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `max_faces` | `INT` | 1 to 50 |
| Required | `min_confidence` | `FLOAT` | 0.01 to 1.0 |
| Required | `resolution_upscale_by` | `FLOAT` | 0.5 to 100 |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-67"></a>

### MeshGraphormer Depth Map Preprocessor Provider (SEGS)

Workflow ID `MeshGraphormerDepthMapPreprocessorProvider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![MeshGraphormer Depth Map Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-067.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-68"></a>

### MiDaS Depth Map Preprocessor Provider (SEGS)

Workflow ID `MiDaS_DepthMap_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![MiDaS Depth Map Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-068.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | 0.0 to 15.707963267948966 |
| Required | `bg_threshold` | `FLOAT` | 0 to 1 |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-69"></a>

### OpenPose Preprocessor Provider (SEGS)

Workflow ID `OpenPose_Preprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![OpenPose Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-069.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `detect_hand` | `BOOLEAN` | Boolean |
| Required | `detect_body` | `BOOLEAN` | Boolean |
| Required | `detect_face` | `BOOLEAN` | Boolean |
| Required | `resolution_upscale_by` | `FLOAT` | 0.5 to 100 |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

<a name="node-70"></a>

### Tile Preprocessor Provider (SEGS)

Workflow ID `TilePreprocessor_Provider_for_SEGS //Inspire` · Menu `InspirePack/SEGS/ControlNet`

![Tile Preprocessor Provider (SEGS) · wiring diagram](../docs-cn/art/node-070.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pyrUp_iters` | `INT` | 1 to 10 |
| Output 1 | `SEGS_PREPROCESSOR` | `SEGS_PREPROCESSOR` | — |

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)
