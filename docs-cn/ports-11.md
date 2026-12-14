# Inspire Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Scheduled PerpNeg CFGGuider (Inspire)](#node-101) | `ScheduledPerpNegCFGGuider //Inspire` | 9 / 0 | `GUIDER` · `SIGMAS` |

<a name="node-101"></a>

### Scheduled PerpNeg CFGGuider (Inspire)

工作流标识 `ScheduledPerpNegCFGGuider //Inspire`　·　菜单 `sampling/custom_sampling/guiders`

![Scheduled PerpNeg CFGGuider (Inspire) · 接线图](art/node-101.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `empty_conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `neg_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `from_cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `to_cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `schedule` | `COMBO` | 下拉选项 |
| 输出 1 | `GUIDER` | `GUIDER` | — |
| 输出 2 | `SIGMAS` | `SIGMAS` | 噪声强度序列 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)
