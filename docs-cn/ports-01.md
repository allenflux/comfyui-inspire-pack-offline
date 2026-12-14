# ComfyUI-Inspire-Pack · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CacheBackendData //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Cache Backend Data (Inspire)"]
    A["key · STRING<br/>tag · STRING<br/>data · *"] -->|必填| N
    N -->|输出| Z["data opt · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `STRING` | 文本 |
| 必填 | `tag` | `STRING` | 文本 |
| 必填 | `data` | `*` | 通配类型 |
| 输出 1 | `data opt` | `*` | 通配类型 |

可作为工作流执行终点。

<a name="node-2"></a>

### Cache Backend Data \[NumberKey\] (Inspire)

工作流标识 `CacheBackendDataNumberKey //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Cache Backend Data  NumberKey  (Inspire)"]
    A["key · INT<br/>tag · STRING<br/>data · *"] -->|必填| N
    N -->|输出| Z["data opt · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `INT` | 整数 |
| 必填 | `tag` | `STRING` | 文本 |
| 必填 | `data` | `*` | 通配类型 |
| 输出 1 | `data opt` | `*` | 通配类型 |

可作为工作流执行终点。

<a name="node-3"></a>

### Cache Backend Data List (Inspire)

工作流标识 `CacheBackendDataList //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Cache Backend Data List (Inspire)"]
    A["key · STRING<br/>tag · STRING<br/>data · *"] -->|必填| N
    N -->|输出| Z["data opt · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `STRING` | 文本 |
| 必填 | `tag` | `STRING` | 文本 |
| 必填 | `data` | `*` | 通配类型 |
| 输出 1 | `data opt` | `*` | 列表 |

可作为工作流执行终点。

<a name="node-4"></a>

### Cache Backend Data List \[NumberKey\] (Inspire)

工作流标识 `CacheBackendDataNumberKeyList //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Cache Backend Data List  NumberKey  (Inspire)"]
    A["key · INT<br/>tag · STRING<br/>data · *"] -->|必填| N
    N -->|输出| Z["data opt · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `INT` | 整数 |
| 必填 | `tag` | `STRING` | 文本 |
| 必填 | `data` | `*` | 通配类型 |
| 输出 1 | `data opt` | `*` | 列表 |

可作为工作流执行终点。

<a name="node-5"></a>

### Is Cached (Inspire)

工作流标识 `IsCached //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Is Cached (Inspire)"]
    A["key · STRING"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-6"></a>

### Remove Backend Data (Inspire)

工作流标识 `RemoveBackendData //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Remove Backend Data (Inspire)"]
    A["key · STRING"] -->|必填| N
    B["signal_opt · *"] -->|可选| N
    N -->|输出| Z["signal · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `STRING` | 文本 |
| 可选 | `signal_opt` | `*` | 通配类型 |
| 输出 1 | `signal` | `*` | 通配类型 |

可作为工作流执行终点。

<a name="node-7"></a>

### Remove Backend Data \[NumberKey\] (Inspire)

工作流标识 `RemoveBackendDataNumberKey //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Remove Backend Data  NumberKey  (Inspire)"]
    A["key · INT"] -->|必填| N
    B["signal_opt · *"] -->|可选| N
    N -->|输出| Z["signal · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `INT` | 整数 |
| 可选 | `signal_opt` | `*` | 通配类型 |
| 输出 1 | `signal` | `*` | 通配类型 |

可作为工作流执行终点。

<a name="node-8"></a>

### Retrieve Backend Data (Inspire)

工作流标识 `RetrieveBackendData //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Retrieve Backend Data (Inspire)"]
    A["key · STRING"] -->|必填| N
    N -->|输出| Z["data · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `data` | `*` | 列表 |

<a name="node-9"></a>

### Retrieve Backend Data \[NumberKey\] (Inspire)

工作流标识 `RetrieveBackendDataNumberKey //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Retrieve Backend Data  NumberKey  (Inspire)"]
    A["key · INT"] -->|必填| N
    N -->|输出| Z["data · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `key` | `INT` | 整数 |
| 输出 1 | `data` | `*` | 列表 |

<a name="node-10"></a>

### Shared Checkpoint Loader (Inspire)

工作流标识 `CheckpointLoaderSimpleShared //Inspire`　·　菜单 `InspirePack/Backend`

```mermaid
flowchart LR
    N["Shared Checkpoint Loader (Inspire)"]
    A["ckpt_name · COMBO<br/>key_opt · STRING"] -->|必填| N
    B["mode · COMBO"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>clip · CLIP<br/>vae · VAE<br/>cache key · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 必填 | `key_opt` | `STRING` | 文本 |
| 可选 | `mode` | `COMBO` | `Auto` / `Override Cache` / `Read Only` |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `clip` | `CLIP` | 文本编码器 |
| 输出 3 | `vae` | `VAE` | 图像编解码器 |
| 输出 4 | `cache key` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
