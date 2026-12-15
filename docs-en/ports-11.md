# Inspire Pack · Node reference

[Node index](nodes.md) · [Previous](ports-10.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Scheduled PerpNeg CFGGuider (Inspire)](#node-101) | `ScheduledPerpNegCFGGuider //Inspire` | 9 / 0 | `GUIDER` · `SIGMAS` |

<a name="node-101"></a>

### Scheduled PerpNeg CFGGuider (Inspire)

Workflow ID `ScheduledPerpNegCFGGuider //Inspire` · Menu `sampling/custom_sampling/guiders`

![Scheduled PerpNeg CFGGuider (Inspire) · wiring diagram](../docs-cn/art/node-101.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `empty_conditioning` | `CONDITIONING` | Conditioning |
| Required | `neg_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `from_cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `to_cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `schedule` | `COMBO` | Dropdown |
| Output 1 | `GUIDER` | `GUIDER` | — |
| Output 2 | `SIGMAS` | `SIGMAS` | Sigma schedule |

[Node index](nodes.md) · [Previous](ports-10.md)
