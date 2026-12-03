# Credits and source provenance

Magic Hour authors the original notebooks and documentation under the root MIT license. This collection does not claim authorship of the underlying generative models, inference libraries, or imported ComfyUI examples.

## ComfyUI graphs

The ten JSON graphs originate in [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/97181282ce2832175ca70e76b5c355c013e3a9a8/templates), revision `97181282ce2832175ca70e76b5c355c013e3a9a8`. Copyright (c) 2023-present Comfy Org. The full permission notice is retained in [licenses/Comfy-Org-MIT.txt](licenses/Comfy-Org-MIT.txt). Names and credits inside the examples are retained.

Changes to the selected examples:

- Qwen edit and layered graphs: the shared Qwen encoder's model URL now points to the Qwen repack rather than the HunyuanVideo repack. Both original files have the same published LFS SHA-256, `cb5636d852a0ea6a9075ab1bef496c0db7aef13c02350571e388aea959c5c0b4`. This changes the download location, not the encoder bytes.
- VACE video-to-video and outpaint graphs: CausVid LoRA nodes are bypassed and labeled. The exact LoRA weight license was not established. Sampling settings otherwise remain upstream defaults; baseline quality/speed has not been measured after bypassing.
- Text file trailing newlines may be normalized. No source image, video, or model binary is copied into the graph bundle.

[source-manifest.json](docs/source-manifest.json) records each original path, Git blob SHA, local file hash, and modification. ComfyUI itself is GPL-3.0; its runtime is not bundled here. Do not assume a graph's MIT license applies to its runtime or models.

## Notebook dependencies

- Pillow supplies image operations. It retains its HPND-style license.
- FFmpeg supplies local encode/decode and subtitle rendering. The executable is not redistributed here; its configured build and codecs determine its applicable terms.
- Hugging Face Diffusers and Transformers, and Qwen and Wan model repositories, publish their own notices and terms. The generation notebooks use the model revisions recorded in their cells and [model-manifest.json](docs/model-manifest.json).
- OpenAI Whisper provides MIT-licensed transcription code and weights. The notebook installs the official `openai-whisper` distribution.

The original notebook wrappers were written for this collection against public project documentation. Private notebooks, internal forks, model optimizations, customer data, personal outputs, and internal source links are not distributed. Example visuals in `examples/` come from our synthetic CPU demos and are covered by the root MIT license.

Model license labels in the manifest are metadata, not a legal conclusion about every component or use. Optional adapters, encoders, input media, and outputs have their own rights. No model weights are distributed by this repository.
