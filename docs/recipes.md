# Recipes

Choose a task first. The graph files are starting points from Comfy Org, not Magic Hour's hosted implementations. All GPU graphs in this collection remain inference previews. [Validation details](validation.md).

## 1. Storyboard or reference sheet

**Use:** compare shot ideas or package a few reference images together. **Input:** images in the order you want. **Output:** a labeled contact sheet, clean panels, and ZIP. [Notebook 01](../notebooks/01_storyboard_and_reference_sheets.ipynb).

Run the shape demo first. For real images, disable the demo and upload them. Choose the number of columns. The notebook preserves aspect ratio and pads to fit; it does not crop or stretch the subject. Keep the separate panel exports for animation inputs. The split operation expects one equal grid without gutters or label rows. For a browser interface and more grid controls, use [Media Grid](https://magichourhq.github.io/media-grid/).

## 2. Export a short clip, poster, and GIF

**Use:** prepare a small set of assets to share. **Input:** one video, optional SRT. **Output:** H.264 MP4, JPEG poster, silent GIF, measured file manifest, and ZIP. [Notebook 02](../notebooks/02_video_delivery_pack.ipynb).

Start with the synthetic pattern demo. Then upload your video and optional SRT. Change `CLIP_SECONDS` to control the export length. The output keeps the input's aspect ratio, uses even dimensions and yuv420p, and caps width at 1280. GIF preview width is 480. Subtitle times refer to the beginning of the clip. Inspect audio and caption timing. This notebook targets ordinary SDR clips; it does not implement HDR color-managed delivery.

## 3. Generate an image with FLUX.1 Schnell

**Input:** a text description. **Output:** PNG. [Graph](../workflows/comfyui/flux_schnell_full_text_to_image.json).

Load the diffusion model, the two text encoders, and the VAE named in the graph. Edit the prompt in `CLIPTextEncodeFlux`. Start at the graph's existing dimensions and sampling settings. Save the seed alongside the prompt before changing either. This uses Schnell, not the separately licensed FLUX.1 dev model. The graph points to an ungated Comfy Org repack; the original Black Forest Labs Hugging Face repository currently has an access-agreement step.

## 4. Generate an image with Qwen Image

**Input:** text. **Output:** PNG. [Graph](../workflows/comfyui/image_qwen_image.json).

Open the embedded generation subgraph to inspect model and sampling controls. The upstream example includes a Lightning option. Start with the intended branch and leave the alternative disabled. For words or logos, compare the rendered lettering at full size rather than assuming it matches the prompt.

## 5. Edit an image with Qwen

**Input:** an image and an edit instruction; the ComfyUI graph also offers additional reference inputs. **Output:** edited image. [Graph](../workflows/comfyui/image_qwen_image_edit_2511.json) · [Notebook 03](../notebooks/03_qwen_image_edit.ipynb).

Start with one image and one change: for example, a background or material change. Keep the original for comparison. The notebook uses the full base model and 40 steps. The graph has FP8 and Lightning options; those are different execution configurations and should not be treated as output-equivalent. Neither path guarantees identity, geometry, or text preservation.

## 6. Separate image layers

**Input:** one image. **Output:** generated layer images. [Graph](../workflows/comfyui/image_qwen_image_layered.json).

Replace the sample input, inspect the embedded layer-generation subgraphs, and start with the existing layer count. Examine alpha edges and reconstruct the image in your editor. The output is generated decomposition, not recovery of the original design file or a guaranteed Photoshop document. Keep the source and export individual layers you actually need.

## 7. Generate or animate a short shot with Wan

**Input:** text, or an image plus motion description. **Output:** short video. [Wan 2.2 5B graph](../workflows/comfyui/video_wan2_2_5B_ti2v.json) · [Wan 2.1 1.3B text-only notebook](../notebooks/04_wan_text_to_video.ipynb).

For the graph, upload a starting image and choose a simple motion. For the notebook, start with one subject action and a fixed camera. The notebook uses an older, smaller model to keep the workflow understandable; it is not a parity claim with the graph. Check the entire output, including the last frame. These generation recipes do not promise speech or audio.

## 8. Connect first and last frames

**Input:** two images, a transition prompt. **Output:** video. [Graph](../workflows/comfyui/video_wan2_2_14B_flf2v.json).

Supply both frame inputs. Keep their composition and geometry compatible. Inspect the high- and low-noise model branches and the optional fast branch before queueing; the example includes alternatives. Start with a modest transition. Two supplied frames constrain the ends but do not guarantee a plausible path between them or exact endpoint reproduction.

## 9. Restyle video with Wan VACE

**Input:** source video and optional visual reference. **Output:** video conditioned by source edges. [Graph](../workflows/comfyui/video_wan_vace_14B_v2v.json).

Replace the example video and reference inputs. Preview the Canny control: weak or noisy edges can lose the structure you want to keep. Start with a short clip. CausVid LoRA nodes are bypassed in this copy because exact weight licensing was not established. Leave them bypassed for the baseline. Compare subject identity, motion, and scene geometry across the full video.

## 10. Expand a video frame with VACE

**Input:** source clip, padding amounts, prompt for the expanded area. **Output:** outpainted video. [Graph](../workflows/comfyui/video_wan_vace_outpainting.json).

Inspect `ImagePadForOutpaint` and the preview mask. Increase one margin at a time. Keep CausVid nodes bypassed unless separately reviewed. Check for seams, flicker, and unintended changes in the original region. A successful export is not proof that the protected region stayed identical.

## 11. Remove an image background

**Input:** image. **Output:** foreground mask and alpha image. [BiRefNet graph](../workflows/comfyui/utility_birefnet_remove_background.json).

Replace the input, download the named BiRefNet model, and inspect both the mask and alpha output. Check hair, transparent material, holes, and fine edges against light and dark backgrounds. The upstream graph previews results; add or connect a save node to the alpha output if you need an exported PNG.

## 12. Upscale a video

**Input:** video. **Output:** upscaled video. [Real-ESRGAN graph](../workflows/comfyui/utility-gan_upscaler.json).

Use the named x4 model and begin with a short source clip. Compare faces, fine text, noise, texture stability, frame count, and audio. Upscaling can invent detail and amplify compression artifacts. For queueing and comparison tools, see [Magic Upscale](https://github.com/magichourhq/magic-upscale), whose supported platforms and current release status are documented separately.

## 13. Create subtitle files

**Input:** audio or video. **Output:** editable SRT/VTT and transcript files. [Whisper notebook](../notebooks/05_whisper_subtitles.ipynb).

Start with a short clip and the default English tiny.en CPU model. Set the language if automatic detection is wrong. Correct names, punctuation, and timing by listening to the original. Upload the corrected SRT with the same clip to Notebook 02 for burned-in captions. Notebook 02 does not generate or translate speech.

## 14. Prepare a precise edit region

**Input:** one image and normalized rectangle coordinates. **Output:** hard/soft/inverted masks, alpha cutout, composite, settings. [Notebook 06](../notebooks/06_masks_and_composites.ipynb) · [ComfyUI mask operations](../workflows/comfyui/basic_mask_operations_and_compositing.json).

White selects the foreground/edit region. Check your destination node's convention before connecting the mask. Notebook 06 uses user-defined boxes, so it includes background inside the box; it is not automatic subject segmentation. Keep the exact input dimensions and inspect feathering at 100%.

## 15. Composite a transparent product asset

**Input:** RGBA cutout and same-sized background. **Output:** PNG. [Original product-composite graph](../workflows/comfyui/product_cutout_composite.json).

Export a cutout from Notebook 09, then load it and a new background. The graph inverts LoadImage's inverse-alpha MASK once and uses ImageCompositeMasked. Resize/pad inputs to the same canvas dimensions first; automatic source stretching is disabled. Check for opaque halos and edge contamination. This graph places existing pixels; it does not generate shadows or change lighting.

## 16. Remove a background on CPU

**Input:** one image. **Output:** mask, RGBA PNG, white-background composite, comparison. [Notebook 09](../notebooks/09_background_removal_cpu.ipynb).

The notebook downloads the approximately 5 MB U²-NetP ONNX model and verifies rembg's published checksum before inference. Reuse the session for your input. The executed demo uses an original synthetic bottle; inspect your own hair, glass, holes, shadows, and fine edges separately. Keep the original mask before manual corrections. No GPU is required.

## 17. Match a color look and export a LUT

**Input:** source and reference stills in the same SDR color space. **Output:** comparison, matched image, strength/settings, 33-point `.cube`. [Notebook 08](../notebooks/08_color_match_and_lut.ipynb).

Start with low strength and compare neutrals and highlights. The method matches each RGB channel's distribution; unrelated scene content can produce a poor grade. The exported LUT was consumed by FFmpeg in local validation. It is an interpolated approximation of the full channel tables, not a log-camera transform or color-managed HDR workflow.

## 18. Make an audio-reactive still montage

**Input:** ordered stills and your own audio. **Output:** MP4, poster, `cuts.json`. [Notebook 07](../notebooks/07_audio_reactive_montage.ipynb).

Start with 8 seconds. The detector measures positive RMS energy changes and suppresses cuts closer than the minimum shot duration. It falls back to simple timed cuts when it finds no onsets. These are provisional loudness-based edit points, not a musical beat grid. Images are letterboxed into 640×360 without stretching. Inspect cut timing and audio, then adjust for the track.

## 19. Sketch an instrumental

**Input:** style/instrument/mood prompt, duration, seed. **Output:** audio and recipe. [Notebook 10](../notebooks/10_ace_step_music.ipynb) · [Instrumental graph](../workflows/comfyui/audio_ace_step_1_t2a_instrumentals.json).

These use ACE-Step v1, not 1.5. Start with one short clip. The notebook pins the public v1 Python source and weight revision; it runs inference directly without opening a server. The graph uses a Comfy Org all-in-one repack, so its sampling path differs. Listen for clipping, abrupt endings, and unintended vocals; an empty lyric field is not a universal guarantee of silence from a singer.

## 20. Generate a song with original lyrics

**Input:** a music prompt and your own lyrics. **Output:** generated audio. [Song graph](../workflows/comfyui/audio_ace_step_1_t2a_song.json).

Replace the example lyrics and tags before queueing. Start with a short section, then listen to every word and phrase. A lyric prompt does not guarantee intelligible singing or exact lyric alignment. Keep the uncompressed result and recipe; edit the ending and loudness deliberately before delivery. No new model-generated audio is included as a quality example here.

## 21. Restyle your own music

**Input:** source audio, prompt/lyrics, denoise settings. **Output:** edited audio. [Music-to-music editing graph](../workflows/comfyui/audio_ace_step_1_m2m_editing.json).

Replace LoadAudio and the example text. This graph encodes the complete audio into latents and runs audio-conditioned sampling; it does not provide a time-region mask. Start with a short clip and low denoise, then compare the full source/result for melody, vocal, and structure changes. This is generative variation, not a lossless DAW operation or guaranteed stem separation.

## 22. Estimate relative depth or surface normals

**Input:** an image. **Output:** depth or normal estimate. [Depth Small notebook](../notebooks/11_depth_maps.ipynb) · [Marigold depth](../workflows/comfyui/image_marigold_v2_depth_estimation.json) · [Marigold normals](../workflows/comfyui/image_marigold_v2_surface_normal_estimation.json).

The notebook selects the Apache-2.0 Small FP32 ONNX model explicitly and runs on CPU. It exports raw relative predictions, a normalized 16-bit PNG, and previews. Its documented contain/pad preprocessing differs from the upstream aspect-preserving resize. Marigold uses a different Qwen-based model stack; it is not the same small CPU path. Inspect edges, reflections, sky, and transparent materials. Map conventions and normalization must match a downstream control model; neither a colorized depth preview nor a surface-normal image is interchangeable with any arbitrary ControlNet input.

## 23. Generate a lighting variation

**Input:** image and lighting instruction. **Output:** edited image. [Qwen relighting graph](../workflows/comfyui/image_qwen_image_edit_2509_relight.json).

Inspect the embedded subgraph's prompt construction, model, Lightning adapter, and dx8152 relighting adapter. Change one lighting property at a time. Compare geometry, labels, faces, and materials with the source; this is a generated edit, not a physically calibrated relighting pass. Both adapters and the base model are separate downloads with their own model cards.

## 24. Interpolate video frames

**Input:** a short video. **Output:** video with intermediate frames. [Native FILM graph](../workflows/comfyui/utility_video_frame_interpolation.json).

This version uses recent ComfyUI core nodes, not the older third-party VFI/VHS packs. Download `film_net_fp16.safetensors` to `models/frame_interpolation/`. Inspect the subgraph's multiplier and FPS multiplier switch: increasing frame count and frame rate together preserves duration; retaining the original FPS creates slow motion. Check cuts, disocclusions, fast limbs, duplicated frames, duration, and audio synchronization. Interpolation cannot recover a real moment that was never captured.

## 25. Generate reference-conditioned video with VACE

**Input:** reference image, prompt, selected model branch. **Output:** generated video. [VACE reference-to-video](../workflows/comfyui/video_wan_vace_14B_ref2v.json).

Despite the upstream filename, this example includes separate **1.3B and 14B branches**; inspect which is active before downloading weights. Replace all reference images. CausVid adapters are bypassed, and this copy uses 32 steps/CFG 5 as an unmeasured baseline. Compare the result's subject and scene across every frame. The reference guides generation but does not guarantee identity or product fidelity.

## New CPU finishing paths

[12 Shot/keyframe pack](../notebooks/12_shot_and_keyframe_pack.ipynb), [13 silent video loops](../notebooks/13_video_loops.ipynb), [14 audio cleanup/loudness](../notebooks/14_audio_cleanup.ipynb), [15 tiled Real-ESRGAN CPU](../notebooks/15_image_upscale_cpu.ipynb), and [16 social image framing](../notebooks/16_social_image_pack.ipynb) include local execution examples. Start with their built-in demos and keep the exported manifest. [Starter kits](../START_HERE.md) connect these outputs to the next step.

[Eight newer graph guides](advanced-graphs.md) explain Klein, regional inpainting, control maps, multi-angle, ACE-Step 1.5, and Wan Fun. These remain runtime/inference previews.

## Further reading

[Comfy Org templates](https://github.com/Comfy-Org/workflow_templates) · [Qwen Image](https://github.com/QwenLM/Qwen-Image) · [Wan](https://github.com/Wan-Video/Wan2.2) · [VACE](https://github.com/ali-vilab/VACE) · [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) · [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) · [Whisper](https://github.com/openai/whisper).
