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

Start with a short clip and the base model. Set the language if automatic detection is wrong. Correct names, punctuation, and timing by listening to the original. Upload the corrected SRT with the same clip to Notebook 02 for burned-in captions. Notebook 02 does not generate or translate speech.

## Further reading

[Comfy Org templates](https://github.com/Comfy-Org/workflow_templates) · [Qwen Image](https://github.com/QwenLM/Qwen-Image) · [Wan](https://github.com/Wan-Video/Wan2.2) · [VACE](https://github.com/ali-vilab/VACE) · [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) · [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) · [Whisper](https://github.com/openai/whisper).
