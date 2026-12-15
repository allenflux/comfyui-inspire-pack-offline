# Inspire Pack · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Cache Backend Data (Inspire)](#node-1) | `CacheBackendData //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data \[NumberKey\] (Inspire)](#node-2) | `CacheBackendDataNumberKey //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data List (Inspire)](#node-3) | `CacheBackendDataList //Inspire` | 3 / 0 | `*` |
| [Cache Backend Data List \[NumberKey\] (Inspire)](#node-4) | `CacheBackendDataNumberKeyList //Inspire` | 3 / 0 | `*` |
| [Is Cached (Inspire)](#node-5) | `IsCached //Inspire` | 1 / 0 | `BOOLEAN` |
| [Remove Backend Data (Inspire)](#node-6) | `RemoveBackendData //Inspire` | 1 / 1 | `*` |
| [Remove Backend Data \[NumberKey\] (Inspire)](#node-7) | `RemoveBackendDataNumberKey //Inspire` | 1 / 1 | `*` |
| [Retrieve Backend Data (Inspire)](#node-8) | `RetrieveBackendData //Inspire` | 1 / 0 | `*` |
| [Retrieve Backend Data \[NumberKey\] (Inspire)](#node-9) | `RetrieveBackendDataNumberKey //Inspire` | 1 / 0 | `*` |
| [Shared Checkpoint Loader (Inspire)](#node-10) | `CheckpointLoaderSimpleShared //Inspire` | 2 / 1 | `MODEL` · `CLIP` · `VAE` … |

<a name="node-1"></a>

### Cache Backend Data (Inspire)

Workflow ID `CacheBackendData //Inspire` · Menu `InspirePack/Backend`

![Cache Backend Data (Inspire) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `STRING` | Text |
| Required | `tag` | `STRING` | Text |
| Required | `data` | `*` | Wildcard |
| Output 1 | `data opt` | `*` | Wildcard |

This node can serve as a workflow output.

<a name="node-2"></a>

### Cache Backend Data \[NumberKey\] (Inspire)

Workflow ID `CacheBackendDataNumberKey //Inspire` · Menu `InspirePack/Backend`

![Cache Backend Data (NumberKey) (Inspire) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `INT` | Integer |
| Required | `tag` | `STRING` | Text |
| Required | `data` | `*` | Wildcard |
| Output 1 | `data opt` | `*` | Wildcard |

This node can serve as a workflow output.

<a name="node-3"></a>

### Cache Backend Data List (Inspire)

Workflow ID `CacheBackendDataList //Inspire` · Menu `InspirePack/Backend`

![Cache Backend Data List (Inspire) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `STRING` | Text |
| Required | `tag` | `STRING` | Text |
| Required | `data` | `*` | Wildcard |
| Output 1 | `data opt` | `*` | List |

This node can serve as a workflow output.

<a name="node-4"></a>

### Cache Backend Data List \[NumberKey\] (Inspire)

Workflow ID `CacheBackendDataNumberKeyList //Inspire` · Menu `InspirePack/Backend`

![Cache Backend Data List (NumberKey) (Inspire) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `INT` | Integer |
| Required | `tag` | `STRING` | Text |
| Required | `data` | `*` | Wildcard |
| Output 1 | `data opt` | `*` | List |

This node can serve as a workflow output.

<a name="node-5"></a>

### Is Cached (Inspire)

Workflow ID `IsCached //Inspire` · Menu `InspirePack/Backend`

![Is Cached (Inspire) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `STRING` | Text |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-6"></a>

### Remove Backend Data (Inspire)

Workflow ID `RemoveBackendData //Inspire` · Menu `InspirePack/Backend`

![Remove Backend Data (Inspire) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `STRING` | Text |
| Optional | `signal_opt` | `*` | Wildcard |
| Output 1 | `signal` | `*` | Wildcard |

This node can serve as a workflow output.

<a name="node-7"></a>

### Remove Backend Data \[NumberKey\] (Inspire)

Workflow ID `RemoveBackendDataNumberKey //Inspire` · Menu `InspirePack/Backend`

![Remove Backend Data (NumberKey) (Inspire) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `INT` | Integer |
| Optional | `signal_opt` | `*` | Wildcard |
| Output 1 | `signal` | `*` | Wildcard |

This node can serve as a workflow output.

<a name="node-8"></a>

### Retrieve Backend Data (Inspire)

Workflow ID `RetrieveBackendData //Inspire` · Menu `InspirePack/Backend`

![Retrieve Backend Data (Inspire) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `STRING` | Text |
| Output 1 | `data` | `*` | List |

<a name="node-9"></a>

### Retrieve Backend Data \[NumberKey\] (Inspire)

Workflow ID `RetrieveBackendDataNumberKey //Inspire` · Menu `InspirePack/Backend`

![Retrieve Backend Data (NumberKey) (Inspire) · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `key` | `INT` | Integer |
| Output 1 | `data` | `*` | List |

<a name="node-10"></a>

### Shared Checkpoint Loader (Inspire)

Workflow ID `CheckpointLoaderSimpleShared //Inspire` · Menu `InspirePack/Backend`

![Shared Checkpoint Loader (Inspire) · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Required | `key_opt` | `STRING` | Text |
| Optional | `mode` | `COMBO` | `Auto` / `Override Cache` / `Read Only` |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `clip` | `CLIP` | Text encoder |
| Output 3 | `vae` | `VAE` | VAE |
| Output 4 | `cache key` | `STRING` | Text |

[Node index](nodes.md) · [Next](ports-02.md)
