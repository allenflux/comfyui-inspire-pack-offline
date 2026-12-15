# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Change Image Batch Size (Inspire)](#node-71) | `ChangeImageBatchSize //Inspire` | 3 / 0 | `IMAGE` |
| [Change Latent Batch Size (Inspire)](#node-72) | `ChangeLatentBatchSize //Inspire` | 3 / 0 | `LATENT` |
| [CLIPTextEncodeWithWeight (Inspire)](#node-73) | `CLIPTextEncodeWithWeight //Inspire` | 4 / 0 | `CONDITIONING` |
| [Color Map To Masks (Inspire)](#node-74) | `ColorMapToMasks //Inspire` | 3 / 0 | `MASK` |
| [FromIPAdapterPipe (Inspire)](#node-75) | `FromIPAdapterPipe //Inspire` | 1 / 0 | `IPADAPTER` · `MODEL` · `CLIP_VISION` … |
| [Image Batch Splitter (Inspire)](#node-76) | `ImageBatchSplitter //Inspire` | 2 / 0 | `IMAGE` |
| [Latent Batch Splitter (Inspire)](#node-77) | `LatentBatchSplitter //Inspire` | 2 / 0 | `LATENT` |
| [List Counter (Inspire)](#node-78) | `ListCounter //Inspire` | 2 / 0 | `INT` |
| [Random Generator for List (Inspire)](#node-79) | `RandomGeneratorForList //Inspire` | 2 / 0 | `*` · `INT` |
| [Remove ControlNet (Inspire)](#node-80) | `RemoveControlNet //Inspire` | 1 / 0 | `CONDITIONING` |

<a name="node-71"></a>

### Change Image Batch Size (Inspire)

Workflow ID `ChangeImageBatchSize //Inspire` · Menu `InspirePack/Util`

![Change Image Batch Size (Inspire) · wiring diagram](../docs-cn/art/node-071.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-72"></a>

### Change Latent Batch Size (Inspire)

Workflow ID `ChangeLatentBatchSize //Inspire` · Menu `InspirePack/Util`

![Change Latent Batch Size (Inspire) · wiring diagram](../docs-cn/art/node-072.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `mode` | `COMBO` | Dropdown |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-73"></a>

### CLIPTextEncodeWithWeight (Inspire)

Workflow ID `CLIPTextEncodeWithWeight //Inspire` · Menu `InspirePack/Util`

![CLIPTextEncodeWithWeight (Inspire) · wiring diagram](../docs-cn/art/node-073.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `add_weight` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-74"></a>

### Color Map To Masks (Inspire)

Workflow ID `ColorMapToMasks //Inspire` · Menu `InspirePack/Util`

![Color Map To Masks (Inspire) · wiring diagram](../docs-cn/art/node-074.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_map` | `IMAGE` | Image batch |
| Required | `min_pixels` | `INT` | Integer |
| Required | `max_count` | `INT` | 0 to 1000 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-75"></a>

### FromIPAdapterPipe (Inspire)

Workflow ID `FromIPAdapterPipe //Inspire` · Menu `InspirePack/Util`

![FromIPAdapterPipe (Inspire) · wiring diagram](../docs-cn/art/node-075.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter_pipe` | `IPADAPTER_PIPE` | — |
| Output 1 | `ipadapter` | `IPADAPTER` | — |
| Output 2 | `model` | `MODEL` | Diffusion model |
| Output 3 | `clip_vision` | `CLIP_VISION` | — |
| Output 4 | `insight_face` | `INSIGHTFACE` | — |

<a name="node-76"></a>

### Image Batch Splitter (Inspire)

Workflow ID `ImageBatchSplitter //Inspire` · Menu `InspirePack/Util`

![Image Batch Splitter (Inspire) · wiring diagram](../docs-cn/art/node-076.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `split_count` | `INT` | 0 to 50 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-77"></a>

### Latent Batch Splitter (Inspire)

Workflow ID `LatentBatchSplitter //Inspire` · Menu `InspirePack/Util`

![Latent Batch Splitter (Inspire) · wiring diagram](../docs-cn/art/node-077.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `split_count` | `INT` | 0 to 50 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-78"></a>

### List Counter (Inspire)

Workflow ID `ListCounter //Inspire` · Menu `InspirePack/Util`

![List Counter (Inspire) · wiring diagram](../docs-cn/art/node-078.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `signal` | `*` | Wildcard |
| Required | `base_value` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-79"></a>

### Random Generator for List (Inspire)

Workflow ID `RandomGeneratorForList //Inspire` · Menu `InspirePack/Util`

![Random Generator for List (Inspire) · wiring diagram](../docs-cn/art/node-079.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `signal` | `*` | Wildcard |
| Required | `seed` | `INT` | Integer |
| Output 1 | `signal` | `*` | Wildcard |
| Output 2 | `random_value` | `INT` | Integer |

<a name="node-80"></a>

### Remove ControlNet (Inspire)

Workflow ID `RemoveControlNet //Inspire` · Menu `InspirePack/Util`

![Remove ControlNet (Inspire) · wiring diagram](../docs-cn/art/node-080.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)
