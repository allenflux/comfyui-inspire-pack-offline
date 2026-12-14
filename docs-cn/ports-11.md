# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Scheduled PerpNeg CFGGuider (Inspire)](#node-101) | `ScheduledPerpNegCFGGuider //Inspire` | 9 / 0 | `GUIDER` · `SIGMAS` |

<a name="node-101"></a>

### Scheduled PerpNeg CFGGuider (Inspire)

工作流标识 `ScheduledPerpNegCFGGuider //Inspire`　·　菜单 `sampling/custom_sampling/guiders`

```mermaid
flowchart LR
    N["Scheduled PerpNeg CFGGuider (Inspire)"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>empty_conditioning · CONDITIONING<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["GUIDER<br/>SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
