# Inspire Pack

[简体中文](README.md) · English

## About

Pair images with prompts for batch generation, apply IP-Adapter to selected regions, and cache data for reuse across runs.

**Features**

- Assign default positive and negative prompts to image lists
- Return a prompt label for each image and prompt pair
- Apply IP-Adapter by region and cache intermediate results

<a name="catalog"></a>

[Browse all 101 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Pair each image with a prompt</summary>

1. Prepare an image list.
2. Write prompts for each image.
3. Pair images and prompts in order.
4. Compare the batch results.

Nodes · [Bind \[ImageList, PromptList\] (Inspire)](docs-en/ports-03.md#node-28)

![Pair each image with a prompt (Chinese diagram)](docs-cn/art/workflow.svg)

![Bind \[ImageList, PromptList\] (Inspire) wiring diagram](docs-cn/art/node-028.svg)

</details>

<details>
<summary>Expand an image batch</summary>

The `simple` mode expands one solid image into a batch with `batch_size=2`.

Example node · [Change Image Batch Size (Inspire)](docs-en/ports-08.md#node-71)

![Expand an image batch](docs-cn/art/node-071.svg)

</details>

## ComfyUI workflow

[Expand an image batch · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/051-inspire-image-batch.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-inspire-pack-offline@1.23.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Bind [ImageList, PromptList] (Inspire)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
