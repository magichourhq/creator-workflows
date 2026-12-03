# Run a ComfyUI workflow

## Install and import

1. Install ComfyUI from its [official installation guide](https://docs.comfy.org/installation). Use a recent release with a current frontend. The collection's source snapshot is ComfyUI commit `84cae57637451eb1f5001605fb502ea823167b80`; this identifies the source checked, not a fully tested runtime.
2. Download this repository as a ZIP and extract it. Open ComfyUI, then use the workflow open/import action or drag one JSON file onto the canvas.
3. Read the notes in the graph. The model names and directories are also recorded in [model-manifest.json](model-manifest.json). Put weights under the matching `ComfyUI/models/` directory. Refresh model lists or restart ComfyUI afterward.
4. Replace all sample inputs. A JSON graph does not contain its example media. Use your own image/video, or an example you have permission to use.
5. Start with one short output and one active save branch. Inspect the generated result before making a batch.

All twenty-eight included graphs use built-in ComfyUI nodes at the recorded source snapshot, including built-in subgraphs. Installing the Magic Hour API nodes is unnecessary. If a node is missing, first check the ComfyUI/frontend versions; do not install an unrelated custom-node pack just because a similar node name appears in a search.

The mask-operations and product-composite graphs need no model. The native FILM interpolation graph uses `models/frame_interpolation/`; it does not require older VFI or VHS custom-node packs. The two Marigold graphs include newer core nodes, so older stable installations may need an update. See [hardware choices](hardware.md).

## Model files and memory

The filenames must match the selected values in the graph. A diffusion model, text encoder, VAE, and LoRA have different roles and directories. Do not substitute files merely because their sizes are similar.

The graph model metadata URLs are pinned to the revisions in [model-manifest.json](model-manifest.json), with per-file sizes and published LFS SHA-256. This fixes download references, not the entire Python/CUDA/runtime environment. [Model download totals](model-downloads.md) include alternative and bypassed branches; choose one branch before downloading. Check each model card, especially optional adapters and shared encoders. Some prose notes may still name upstream alternatives that are outside the manifest.

Start with fewer frames or smaller dimensions if the model fits but generation runs out of memory. That will not fix a model that cannot load at all. Quantization and CPU offloading change performance and memory behavior; they are not free speedups. No per-GPU fit table is claimed for this collection.

The Qwen edit/layered graphs point their shared text encoder to the Qwen repository. Its published LFS SHA-256 matches the original graph's encoder bytes. VACE CausVid LoRA nodes are explicitly bypassed. Leave them bypassed unless you independently establish permission for the exact weights and want to evaluate that branch. Baseline output quality may differ from the accelerated upstream example.

## Common problems

| Symptom | Check |
| --- | --- |
| A node or subgraph appears unknown | Update ComfyUI and its frontend together. Embedded subgraphs need frontend support. |
| A model is missing from a dropdown | Correct folder, exact filename, completed download, refreshed lists. |
| An input cannot be found | Replace every LoadImage/LoadVideo sample path. Multiple branches can have separate inputs. |
| Queueing does nothing useful | Make sure the intended output branch is enabled and connected. Some upstream examples contain alternatives. |
| Video changes identity or drifts | Try a shorter shot and a narrower prompt. A workflow does not guarantee identity preservation. |
| Output has no sound | Some models generate silent video. Check whether the graph passes source audio through CreateVideo. |
| Upscaled texture looks invented | Compare at 100% and retain the source. More pixels are not necessarily more detail. |

For a precise report, include the graph filename, ComfyUI commit or version, frontend version, GPU, failing step, and a small nonprivate input. See [validation scope](validation.md).

## Additional generation paths

See [eight newer graph guides](advanced-graphs.md) for Klein 4B, regional/union controls, multi-angle, ACE-Step 1.5, and Wan Fun. The Wan Fun upstream “inpaint” filename means start/end conditioning in this copied graph; it is not a spatial video-mask editor.
