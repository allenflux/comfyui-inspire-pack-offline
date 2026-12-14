# Inspire Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ChangeImageBatchSize //Inspire`　·　菜单 `InspirePack/Util`

![Change Image Batch Size (Inspire) · 接线图](art/node-071.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-72"></a>

### Change Latent Batch Size (Inspire)

工作流标识 `ChangeLatentBatchSize //Inspire`　·　菜单 `InspirePack/Util`

![Change Latent Batch Size (Inspire) · 接线图](art/node-072.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-73"></a>

### CLIPTextEncodeWithWeight (Inspire)

工作流标识 `CLIPTextEncodeWithWeight //Inspire`　·　菜单 `InspirePack/Util`

![CLIPTextEncodeWithWeight (Inspire) · 接线图](art/node-073.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `add_weight` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-74"></a>

### Color Map To Masks (Inspire)

工作流标识 `ColorMapToMasks //Inspire`　·　菜单 `InspirePack/Util`

![Color Map To Masks (Inspire) · 接线图](art/node-074.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_map` | `IMAGE` | 图像批次 |
| 必填 | `min_pixels` | `INT` | 整数 |
| 必填 | `max_count` | `INT` | 0 ～ 1000 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-75"></a>

### FromIPAdapterPipe (Inspire)

工作流标识 `FromIPAdapterPipe //Inspire`　·　菜单 `InspirePack/Util`

![FromIPAdapterPipe (Inspire) · 接线图](art/node-075.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter_pipe` | `IPADAPTER_PIPE` | — |
| 输出 1 | `ipadapter` | `IPADAPTER` | — |
| 输出 2 | `model` | `MODEL` | 扩散模型 |
| 输出 3 | `clip_vision` | `CLIP_VISION` | — |
| 输出 4 | `insight_face` | `INSIGHTFACE` | — |

<a name="node-76"></a>

### Image Batch Splitter (Inspire)

工作流标识 `ImageBatchSplitter //Inspire`　·　菜单 `InspirePack/Util`

![Image Batch Splitter (Inspire) · 接线图](art/node-076.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `split_count` | `INT` | 0 ～ 50 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-77"></a>

### Latent Batch Splitter (Inspire)

工作流标识 `LatentBatchSplitter //Inspire`　·　菜单 `InspirePack/Util`

![Latent Batch Splitter (Inspire) · 接线图](art/node-077.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `split_count` | `INT` | 0 ～ 50 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-78"></a>

### List Counter (Inspire)

工作流标识 `ListCounter //Inspire`　·　菜单 `InspirePack/Util`

![List Counter (Inspire) · 接线图](art/node-078.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `signal` | `*` | 通配类型 |
| 必填 | `base_value` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-79"></a>

### Random Generator for List (Inspire)

工作流标识 `RandomGeneratorForList //Inspire`　·　菜单 `InspirePack/Util`

![Random Generator for List (Inspire) · 接线图](art/node-079.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `signal` | `*` | 通配类型 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `signal` | `*` | 通配类型 |
| 输出 2 | `random_value` | `INT` | 整数 |

<a name="node-80"></a>

### Remove ControlNet (Inspire)

工作流标识 `RemoveControlNet //Inspire`　·　菜单 `InspirePack/Util`

![Remove ControlNet (Inspire) · 接线图](art/node-080.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)
