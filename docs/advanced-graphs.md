# Generation and editing paths

These are credited Comfy Org examples from the same pinned template snapshot as the rest of the collection. Their structure, node identifiers, model references, and download availability were checked. No fresh ComfyUI runtime import, GPU inference, memory-fit, timing, or output-quality claim is made. Use a short, nonprivate input and one active branch first.

## FLUX.2 Klein 4B: text to image

[Graph](../workflows/comfyui/image_flux2_klein_text_to_image.json). **Input:** text and seed. **Output:** image. The upstream graph includes base/distilled alternatives. Inspect the active model and sampling branch before downloading both. Keep a concrete subject, setting, and composition in the first prompt.

This copy uses the Apache-2.0 Klein model family for diffusion/encoder/VAE download references. The Klein VAE serialization differs from the upstream graph's dev-repack VAE; byte identity or output parity is not claimed. A four-billion-parameter model is not a four-GB memory guarantee.

## FLUX.2 Klein: reference editing

[Graph](../workflows/comfyui/image_flux2_klein_image_edit_4b_distilled.json). **Input:** reference image(s) and an instruction. **Output:** edited image. Inspect the embedded single/multiple-reference branches and replace every LoadImage input. Start with one change and retain the source for a direct comparison.

The diffusion file is the 4B FP8 distilled variant. The encoder/VAE links use the Klein family. Check the selected filenames as well as the folders; the graph is a separate inference path from the Qwen notebook and has no output-parity claim.

## Qwen InstantX: regional inpainting

[Graph](../workflows/comfyui/image_qwen_image_instantx_inpainting_controlnet.json). **Input:** image, edit mask, instruction. **Output:** edited/composited image. The example includes alternative subgraphs and padded-region handling. Choose one branch and inspect the mask preview before queueing.

[Notebook 06](../notebooks/06_masks_and_composites.ipynb) can prepare a same-sized white-edit/black-preserve mask. Use the intended ImageToMask channel when importing it; LoadImage's alpha-derived MASK has a different inversion convention. Compare the entire result, including supposedly protected pixels and feathered boundaries. A mask alone does not establish exact preservation.

## Qwen Union: structure-guided images

[Graph](../workflows/comfyui/image_qwen_image_union_control_lora.json). **Input:** reference/control image and text. **Output:** conditioned image. The supplied example prepares a Canny map; preview the edge map first and inspect the reference-latent/control branch.

Do not interchange arbitrary depth, pose, and RGB maps merely because their dimensions match. Other control modalities require the upstream model's documented input convention and appropriate preprocessing. This collection's copied graph is not a fresh validation of every advertised modality.

## Qwen multi-angle

[Graph](../workflows/comfyui/template_qwen_multiangle.app.json). **Input:** image and CameraAngle controls. **Output:** generated viewpoint. Open the generation subgraph and inspect the multiple-angle adapter, model, and fast/baseline controls.

Keep the scene simple and change one camera control at a time. Newly exposed surfaces are generated guesses; a single image cannot supply the true hidden geometry or exact product details. Check logos, symmetry, proportions, and occlusion. The shared text encoder points to the previously matched Qwen-family encoder rather than the unrelated repack location in the upstream example.

## ACE-Step 1.5 split models

[Graph](../workflows/comfyui/audio_ace_step_1_5_split.json). **Input:** musical description, lyrics/metadata controls, duration, seed. **Output:** audio. This uses the 1.5 turbo diffusion model, two ACE text encoders, and its VAE as separate files. It is a separate path from the v1 notebook and graphs.

Start with original tags/lyrics and one short duration. Inspect which duration/seed values are connected through primitive controls. Listen to the complete export, not only the opening. No new music output is represented by the synthetic montage click track.

## Wan 2.2 Fun 5B control

[Graph](../workflows/comfyui/video_wan2_2_5B_fun_control.json). **Input:** source video, reference, and prompt. **Output:** controlled video. The supplied example extracts video components and Canny structure. Inspect that control map and the active reference before sampling.

Compare motion, subject shape, and the ending, then confirm duration/frame count/audio. Generation conditioned on source structure can still drift. Its model is different from the plain Wan 2.2 5B image-to-video model.

## Wan 2.2 Fun start/end conditioning

[Graph](../workflows/comfyui/video_wan2_2_5B_fun_inpaint.json). **Input:** starting image and optional ending image, plus a prompt. **Output:** video. The upstream filename says “inpaint,” but this copied graph's `WanFunInpaintToVideo` controls are start/end image conditioning. It is not a painted spatial-mask video editor.

Use geometrically compatible endpoints and inspect the full transition. It does not guarantee exact endpoint reproduction or plausible unseen motion. Use Qwen InstantX above for a separate image-region editing task.

## Z-Image Turbo: text to image

[Graph](../workflows/comfyui/image_z_image_turbo.json). **Input:** prompt, dimensions, and seed. **Output:** image. The supplied template uses the Z-Image Turbo diffusion model, Qwen3 4B encoder, and `ae.safetensors`. Keep the template's initial sampler settings for a first run; the word “Turbo” is not a measured speed or hardware-fit result here.

The [upstream model](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) and [Comfy Org repack](https://huggingface.co/Comfy-Org/z_image_turbo) declare Apache-2.0. Use the exact files in the manifest; other Z-Image variants have separate weights and recipes.

## Z-Image Turbo Union: edge-conditioned generation

[Graph](../workflows/comfyui/image_z_image_turbo_fun_union_controlnet.json). **Input:** reference image and prompt. **Output:** a generated image conditioned by its Canny edges. Preview the Canny branch and retain only the edges that describe the structure you want.

The [Union control weight](https://huggingface.co/alibaba-pai/Z-Image-Turbo-Fun-Controlnet-Union) goes into **`models/model_patches/`**, as the `ModelPatchLoader` expects. It is not a conventional ControlNet-folder download. The copied graph exercises the edge-conditioning path; arbitrary pose/depth maps are not validated by it. Conditioning does not promise exact geometry or protected pixels.

## LongCat: text to image

[Graph](../workflows/comfyui/image_longcat_text_to_image.json). **Input:** prompt, resolution, and seed. **Output:** image. Inspect the embedded generation subgraph, its resolution selector, guidance, and the active diffusion model.

The [upstream LongCat Image](https://huggingface.co/meituan-longcat/LongCat-Image) declares Apache-2.0. The shared Qwen encoder link in this copy points to the byte-identical Qwen-family repack; both original LFS hashes were compared. A shared encoder does not make LongCat and Qwen sampling interchangeable.

## LongCat: image editing

[Graph](../workflows/comfyui/image_longcat_image_edit.json). **Input:** one image and an edit instruction. **Output:** edited image and source/result comparison. Replace the example image and keep one specific edit in the first instruction. Inspect subject shape, typography, color, and details beyond the requested change.

The [upstream edit model](https://huggingface.co/meituan-longcat/LongCat-Image-Edit) declares Apache-2.0. The diffusion download now points to the byte-identical Comfy Org repack, with both source LFS hashes compared. This graph has no spatial protection mask; an instruction does not establish exact preservation of the remaining image.

## Chroma1-HD: text to image

[Graph](../workflows/comfyui/image_chroma_text_to_image.json). **Input:** positive/negative prompts, seed, dimensions, and sampler settings. **Output:** image. The graph uses the mixed FP8 Chroma1-HD repack and the T5 encoder, with explicit tokenizer-padding controls. These controls exist in the pinned ComfyUI core snapshot; runtime compatibility remains unexecuted.

The [original model](https://huggingface.co/lodestones/Chroma1-HD), [FP8 conversion](https://huggingface.co/silveroxides/Chroma1-HD-fp8-scaled), and [Comfy Org repack](https://huggingface.co/Comfy-Org/Chroma1-HD_repackaged) declare Apache-2.0. Quantization does not imply identical output to the original precision.

## Ovis-Image: text to image

[Graph](../workflows/comfyui/image_ovis_text_to_image.json). **Input:** prompt, dimensions, and seed. **Output:** image. Load the Ovis diffusion model and **Ovis 2.5 encoder**, plus the named VAE. The text encoder differs from the Qwen and T5 paths above; match the selected filename and loader type.

The [upstream Ovis-Image-7B](https://huggingface.co/ATH-MaaS/Ovis-Image-7B) and [Comfy Org repack](https://huggingface.co/Comfy-Org/Ovis-Image) declare Apache-2.0. No comparative image-quality, text-rendering, timing, or memory benchmark is claimed for these added families.

All model URLs, revisions, bytes, and supplied LFS hashes are in [model-manifest.json](model-manifest.json). [Download footprint guide](model-downloads.md) · [Hardware](hardware.md) · [Credits and modifications](../NOTICE.md).
