# Model download footprints

These are the sizes of **all distinct model files referenced by each graph**, including alternative/bypassed branches. They are download/disk totals, **not VRAM requirements**, active-branch totals, or measured peak memory. Choose a branch before downloading. Notebook packages, caches, working tensors, and outputs add more space.

Every model metadata URL is revision-pinned, and every listed binary has its published LFS SHA-256 in [model-manifest.json](model-manifest.json). Use that manifest when a prose note in an upstream example offers alternative files. Runtime/package versions remain a separate choice.

| Graph | Referenced files | Total GiB |
| --- | ---: | ---: |
| [flux_schnell_full_text_to_image](../workflows/comfyui/flux_schnell_full_text_to_image.json) | 4 | 31.81 |
| [image_qwen_image](../workflows/comfyui/image_qwen_image.json) | 4 | 29.59 |
| [image_qwen_image_edit_2511](../workflows/comfyui/image_qwen_image_edit_2511.json) | 4 | 28.89 |
| [image_qwen_image_layered](../workflows/comfyui/image_qwen_image_layered.json) | 3 | 47.03 |
| [video_wan2_2_5B_ti2v](../workflows/comfyui/video_wan2_2_5B_ti2v.json) | 3 | 16.90 |
| [video_wan2_2_14B_flf2v](../workflows/comfyui/video_wan2_2_14B_flf2v.json) | 6 | 35.42 |
| [video_wan_vace_14B_v2v](../workflows/comfyui/video_wan_vace_14B_v2v.json) | 7 | 53.79 |
| [video_wan_vace_outpainting](../workflows/comfyui/video_wan_vace_outpainting.json) | 7 | 53.79 |
| [utility-gan_upscaler](../workflows/comfyui/utility-gan_upscaler.json) | 1 | 0.06 |
| [utility_birefnet_remove_background](../workflows/comfyui/utility_birefnet_remove_background.json) | 1 | 0.41 |
| [audio_ace_step_1_t2a_instrumentals](../workflows/comfyui/audio_ace_step_1_t2a_instrumentals.json) | 1 | 7.17 |
| [audio_ace_step_1_t2a_song](../workflows/comfyui/audio_ace_step_1_t2a_song.json) | 1 | 7.17 |
| [audio_ace_step_1_m2m_editing](../workflows/comfyui/audio_ace_step_1_m2m_editing.json) | 1 | 7.17 |
| [image_marigold_v2_depth_estimation](../workflows/comfyui/image_marigold_v2_depth_estimation.json) | 4 | 20.92 |
| [image_marigold_v2_surface_normal_estimation](../workflows/comfyui/image_marigold_v2_surface_normal_estimation.json) | 4 | 20.92 |
| [image_qwen_image_edit_2509_relight](../workflows/comfyui/image_qwen_image_edit_2509_relight.json) | 5 | 29.02 |
| [basic_mask_operations_and_compositing](../workflows/comfyui/basic_mask_operations_and_compositing.json) | 0 | 0.00 |
| [utility_video_frame_interpolation](../workflows/comfyui/utility_video_frame_interpolation.json) | 1 | 0.06 |
| [video_wan_vace_14B_ref2v](../workflows/comfyui/video_wan_vace_14B_ref2v.json) | 7 | 53.79 |
| [product_cutout_composite](../workflows/comfyui/product_cutout_composite.json) | 0 | 0.00 |
| [image_qwen_image_instantx_inpainting_controlnet](../workflows/comfyui/image_qwen_image_instantx_inpainting_controlnet.json) | 5 | 33.53 |
| [image_qwen_image_union_control_lora](../workflows/comfyui/image_qwen_image_union_control_lora.json) | 5 | 30.47 |
| [template_qwen_multiangle.app](../workflows/comfyui/template_qwen_multiangle.app.json) | 5 | 29.13 |
| [audio_ace_step_1_5_split](../workflows/comfyui/audio_ace_step_1_5_split.json) | 4 | 9.34 |
| [image_flux2_klein_text_to_image](../workflows/comfyui/image_flux2_klein_text_to_image.json) | 4 | 22.24 |
| [image_flux2_klein_image_edit_4b_distilled](../workflows/comfyui/image_flux2_klein_image_edit_4b_distilled.json) | 3 | 11.60 |
| [video_wan2_2_5B_fun_control](../workflows/comfyui/video_wan2_2_5B_fun_control.json) | 3 | 16.90 |
| [video_wan2_2_5B_fun_inpaint](../workflows/comfyui/video_wan2_2_5B_fun_inpaint.json) | 3 | 16.90 |
| [image_chroma_text_to_image](../workflows/comfyui/image_chroma_text_to_image.json) | 3 | 13.68 |
| [image_longcat_image_edit](../workflows/comfyui/image_longcat_image_edit.json) | 3 | 20.73 |
| [image_longcat_text_to_image](../workflows/comfyui/image_longcat_text_to_image.json) | 3 | 20.73 |
| [image_ovis_text_to_image](../workflows/comfyui/image_ovis_text_to_image.json) | 3 | 18.83 |
| [image_z_image_turbo](../workflows/comfyui/image_z_image_turbo.json) | 3 | 19.27 |
| [image_z_image_turbo_fun_union_controlnet](../workflows/comfyui/image_z_image_turbo_fun_union_controlnet.json) | 4 | 22.16 |

The mask-operations and product-composite graphs need no weights. CausVid references stay in the provenance catalog but are bypassed; their exact weight license was not established. Their inclusion in a total is not an instruction to download or enable them.

For CPU model notebook downloads: U²-NetP about 5 MB, Whisper tiny.en about 78 MB including tokenizer/config, Depth Anything Small FP32 about 99 MB, Real-ESRGAN FP32 about 67 MB, Kokoro quantized model plus selected voice about 93 MB, and LaMa FP32 about 208 MB. The video-cutout notebook reuses U²-NetP; audiogram/caption rendering adds no model download. These decimal MB values describe weights/files, not total installed environments.

Klein text-to-image contains base/distilled alternatives. VACE examples can contain 1.3B/14B alternatives. Downloading every referenced file is unnecessary for a first run. [Start here](../START_HERE.md) · [Hardware guide](hardware.md).
