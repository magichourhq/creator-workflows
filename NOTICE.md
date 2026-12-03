# Credits and source provenance

Magic Hour authors the original notebooks and documentation under the root MIT license. This collection does not claim authorship of the underlying generative models, inference libraries, or imported ComfyUI examples.

## ComfyUI graphs

Thirty-three JSON graphs originate in [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/97181282ce2832175ca70e76b5c355c013e3a9a8/templates), revision `97181282ce2832175ca70e76b5c355c013e3a9a8`. Copyright (c) 2023-present Comfy Org. The full permission notice is retained in [licenses/Comfy-Org-MIT.txt](licenses/Comfy-Org-MIT.txt). Names and credits inside the examples are retained.

Changes to the selected examples:

- Qwen edit and layered graphs: the shared Qwen encoder's model URL now points to the Qwen repack rather than the HunyuanVideo repack. Both original files have the same published LFS SHA-256, `cb5636d852a0ea6a9075ab1bef496c0db7aef13c02350571e388aea959c5c0b4`. This changes the download location, not the encoder bytes.
- VACE video-to-video, outpaint, and reference-to-video graphs: CausVid LoRA nodes are bypassed and labeled. The exact LoRA weight license was not established. Video-to-video/outpaint sampling settings retain upstream defaults; baseline quality/speed has not been measured after bypassing.
- The new VACE reference-to-video graph uses 32 steps and CFG 5 for the LoRA-free baseline. Its output quality has not been measured.
- `product_cutout_composite.json` is original Magic Hour wiring built from core nodes; standard node UI records are adapted from the credited Comfy Org mask example.
- Eight further templates add Klein generation/editing, Qwen regional/union/angle controls, ACE-Step 1.5, and Wan Fun control/start-end paths. Klein VAE/encoder URLs use the Apache-2.0 Klein family; its VAE serialization differs from the upstream dev repack, so byte/output identity is not claimed. The multi-angle shared Qwen encoder points to the established matching Qwen-family file.
- Six further templates add Z-Image Turbo/Union edges, LongCat generation/editing, Chroma, and Ovis. The LongCat generation encoder uses the established byte-identical Qwen repack. The LongCat edit diffusion URL uses the byte-identical Comfy Org repack: both sources publish SHA-256 `8e65ba6ab2f6b323c1619347cd681e4ff78a017b608c82c7bf30f1d125925fab`. Wiring and sampler settings stay unchanged.
- All model metadata URLs are pinned to the model-manifest revisions. Matching prose download references are pinned where the manifest covers them. Graph connections otherwise retain their recorded upstream content, except the explicitly described VACE settings and original composite graph.
- Text file trailing newlines may be normalized. No source image, video, or model binary is copied into the graph bundle.

[source-manifest.json](docs/source-manifest.json) records each original path, Git blob SHA, local file hash, and modification. ComfyUI itself is GPL-3.0; its runtime is not bundled here. Do not assume a graph's MIT license applies to its runtime or models.

## Notebook dependencies

- Pillow supplies image operations. It retains its HPND-style license.
- FFmpeg supplies local encode/decode and subtitle rendering. The executable is not redistributed here; its configured build and codecs determine its applicable terms.
- Hugging Face Diffusers and Transformers, and Qwen and Wan model repositories, publish their own notices and terms. The generation notebooks use the model revisions recorded in their cells and [model-manifest.json](docs/model-manifest.json).
- U²-NetP supplies compact segmentation through ONNX Runtime. Its ONNX download is maintained by Daniel Gatis/rembg; the notebook cites upstream and records the verified model hash. No upstream runtime code is bundled.
- ACE-Step v1 supplies music generation. Its Python source and model revisions are pinned in Notebook 10; ACE-Step 1.5 is a separate upstream implementation.
- Depth Anything V2 Small supplies relative depth through the credited ONNX conversion in Notebook 11. Small is selected explicitly; other model sizes can have different licenses.
- Marigold v2 supplies the imported depth/normal graphs; dx8152 supplies the relighting adapter used in the Qwen example; Google Research FILM supplies interpolation through the Comfy Org repack. See the manifest for model cards and notices.
- OpenAI Whisper supplies the original MIT-licensed speech model. Notebook 05 now uses the MIT-licensed faster-whisper implementation and Systran tiny.en conversion with CTranslate2/PyAV; PyAV is pinned to 16.0.1 for the checked compatibility path. The exact model/config/tokenizer files are pinned and hashed.
- ONNX Runtime executes the compact CPU models. The Depth Anything ONNX conversion is credited to onnx-community. The Real-ESRGAN ONNX conversion is credited to othytenk, with the official Real-ESRGAN model authors and BSD-3-Clause terms preserved in the model/source links.
- Kokoro v1.0 supplies synthetic narration. Hexgrad's model and the selected onnx-community conversion/voice files declare Apache-2.0. The kokoro-onnx wrapper is MIT; phonemizer and eSpeak NG retain their separate GPL terms. No phonemizer runtime or model weights are bundled here.
- LaMa supplies masked image inpainting. The original advimman project and Carve's fixed-512 FP32 ONNX conversion declare Apache-2.0. Notebook 18 credits both and uses an original mask/preprocessing/export wrapper.
- Z-Image/Tongyi-MAI and its Alibaba PAI Union adapter, LongCat/Meituan, Chroma/lodestones with silveroxides' FP8 conversion, and Ovis/ATH-MaaS supply the added image model families. Their upstream and repack cards are linked in the advanced guide; recorded repository licenses are Apache-2.0. None is claimed as a Magic Hour model or implementation.

The original notebook wrappers were written for this collection against public project documentation. Private notebooks, internal forks, model optimizations, customer data, personal outputs, and internal source links are not distributed. Original synthetic examples in `examples/` are covered by the root MIT license. A public-domain USDA object photograph and its derivatives have their own source/provenance record in [examples/CREDITS.md](examples/CREDITS.md). The government photo is not claimed as Magic Hour artwork. The synthesized narration uses eSpeak NG, not a captured person's voice.

Model license labels in the manifest are metadata, not a legal conclusion about every component or use. Optional adapters, encoders, input media, and outputs have their own rights. No model weights are distributed by this repository.
