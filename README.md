# Creator Workflows by Magic Hour

**Make the asset. Keep the files. Finish the project.**

Colab notebooks and ComfyUI graphs for images, video, audio, and the work between generations: references, masks, captions, color, crops, loops, and delivery.

**21 notebooks · 34 ComfyUI graphs · 6 starter kits · 18 locally executed CPU notebook demos**

No Magic Hour account or API key. Model downloads and compute are separate. Original notebook wrappers and guides are MIT; 33 graphs are credited Comfy Org examples and one has original product-compositing wiring. [Credits](NOTICE.md) · [What actually ran](docs/validation.md).

**[Start here](START_HERE.md)** · **[Starter kits](#build-a-complete-project)** · **[Output gallery](examples/README.md)** · **[Full catalog](docs/catalog.json)**

## Try something that runs on CPU

| Make this | Open in Colab | Files you keep |
| --- | --- | --- |
| A voiceover from your script | [17 Kokoro voiceover](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/17_kokoro_voiceover_cpu.ipynb) | 24 kHz WAV, script, model/settings manifest |
| Remove a masked object | [18 LaMa repair](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/18_lama_object_removal_cpu.ipynb) | Repaired image, exact mask, source comparison |
| Transparent frames from a short clip | [19 Video cutout](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/19_video_cutout_cpu.ipynb) | RGBA/mask PNG sequences, composite preview |
| A vertical waveform video | [20 Audiogram](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/20_audiogram_video.ipynb) | MP4, poster, editable background artwork |
| Animated word highlights | [21 Word captions](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/21_word_highlight_captions.ipynb) | Editable ASS, timing JSON, captioned MP4 |
| Clean subject cutout | [09 Background removal](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/09_background_removal_cpu.ipynb) | Mask, transparent PNG, white composite |
| Editable captions | [05 Whisper](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/05_whisper_subtitles.ipynb) | SRT, VTT, TXT, TSV, word/segment JSON |
| Larger image with a baseline comparison | [15 Real-ESRGAN](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/15_image_upscale_cpu.ipynb) | 4× PNG, Lanczos baseline, model recipe |
| Relative depth map | [11 Depth Anything Small](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/11_depth_maps.ipynb) | Raw predictions, 16-bit map, colored preview |
| Shot references from a clip | [12 Shot pack](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/12_shot_and_keyframe_pack.ipynb) | Keyframes, shot times, contact sheet |
| Short video loop | [13 Loop maker](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/13_video_loops.ipynb) | Silent crossfaded MP4, GIF, boundary preview |
| Cleaner, measured dialogue audio | [14 Audio cleanup](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/14_audio_cleanup.ipynb) | Before/after WAV, loudness measurements |
| Vertical, square, and wide images | [16 Social reframing](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/16_social_image_pack.ipynb) | Clean crops, separate guides, contact sheet |
| Storyboard / reference grid | [01 Storyboard](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/01_storyboard_and_reference_sheets.ipynb) | Labeled sheet, clean panels, ZIP |
| Hard/soft edit masks | [06 Masks](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/06_masks_and_composites.ipynb) | Region masks, cutout, composite |
| A reusable color look | [08 Color match](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/08_color_match_and_lut.ipynb) | Comparison PNGs, `.cube` LUT |
| Audio-reactive still montage | [07 Montage](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/07_audio_reactive_montage.ipynb) | MP4, cut times, poster |
| Sharing / delivery package | [02 Delivery](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/02_video_delivery_pack.ipynb) | Captioned MP4, poster, GIF, ZIP |

Run the built-in demo first, then use your own input. The model paths above include actual CPU inference receipts for speech synthesis, transcription, segmentation, inpainting, depth, and upscaling. Hosted Colab buttons and fresh-machine installs are separate checks. [Hardware and downloads](docs/hardware.md).

## See the output

LaMa removes a masked vase and its shadow from an original drawing. The repair is generated; compare edges and invented structure.

![Source, edit mask, and actual CPU LaMa repair](examples/object-removal-demo.png)

[Make a narrated reel](kits/narrated-reel/README.md): script → Kokoro WAV → Whisper word times → waveform video → editable animated captions. That complete CPU handoff ran locally. [Watch the actual result](examples/narrated-reel-demo.mp4) · [Get the voiceover](examples/kokoro-voiceover.wav).

Actual U²-NetP inference: source photograph → predicted mask → white-background composite.

![Actual background-removal output on a public-domain object photo](examples/apple-removal-demo.png)

Photo: Scott Bauer / USDA ARS, K7602-2, public domain. [Source and modifications](examples/CREDITS.md). This demonstrates one object photo, not a broad segmentation benchmark.

A downsampled copy enlarged with Lanczos and Real-ESRGAN:

![Lanczos baseline and actual CPU Real-ESRGAN output](examples/apple-upscale-demo.png)

Upscaling can invent texture and change small details. Compare with the source and keep the baseline. [More outputs, audio, loops, and transcripts](examples/README.md).

## Build a complete project

| Starter kit | Follow the files from input to output |
| --- | --- |
| [Narrated reel](kits/narrated-reel/README.md) | Script → voiceover → word timing → waveform video → animated captions |
| [Motion cutout](kits/motion-cutout/README.md) | Short clip → transparent PNG sequence → editable masks → new background |
| [Product studio](kits/product-studio/README.md) | Photo → cutout → background composite → social crops; optional relighting |
| [Captioned dialogue](kits/captioned-dialogue/README.md) | Narration → corrected captions → measured audio cleanup → delivery pack |
| [Shot lab](kits/shot-lab/README.md) | Video → shot references → storyboard → loop or generated transition |
| [Music visualizer](kits/music-visualizer/README.md) | Your audio + stills → montage; optional original music sketch |

Each kit names its inputs, exports, handoff files, and checks. [Six additional project walkthroughs](docs/projects.md).

## Generate or edit with ComfyUI

**Graph previews:** source, model references, and connections checked. No fresh ComfyUI runtime import or GPU inference is claimed. Start with one active branch and a short input. [Import/setup](docs/comfyui.md) · [Model sizes and exact downloads](docs/model-downloads.md) · [Recipes](docs/recipes.md).

| Task | Graphs |
| --- | --- |
| Generate images | [Z-Image Turbo](workflows/comfyui/image_z_image_turbo.json) · [LongCat](workflows/comfyui/image_longcat_text_to_image.json) · [Chroma](workflows/comfyui/image_chroma_text_to_image.json) · [Ovis](workflows/comfyui/image_ovis_text_to_image.json) · [FLUX.1 Schnell](workflows/comfyui/flux_schnell_full_text_to_image.json) · [FLUX.2 Klein 4B](workflows/comfyui/image_flux2_klein_text_to_image.json) · [Qwen Image](workflows/comfyui/image_qwen_image.json) |
| Edit with references | [LongCat edit](workflows/comfyui/image_longcat_image_edit.json) · [Qwen Edit](workflows/comfyui/image_qwen_image_edit_2511.json) · [FLUX.2 Klein edit](workflows/comfyui/image_flux2_klein_image_edit_4b_distilled.json) |
| Edit a region or keep a control map | [Z-Image Union edges](workflows/comfyui/image_z_image_turbo_fun_union_controlnet.json) · [Qwen InstantX inpaint](workflows/comfyui/image_qwen_image_instantx_inpainting_controlnet.json) · [Qwen Union control](workflows/comfyui/image_qwen_image_union_control_lora.json) |
| Change angle, light, or layers | [Multi-angle](workflows/comfyui/template_qwen_multiangle.app.json) · [Relight](workflows/comfyui/image_qwen_image_edit_2509_relight.json) · [Layers](workflows/comfyui/image_qwen_image_layered.json) |
| Animate an image or connect endpoints | [Wan 2.2 5B](workflows/comfyui/video_wan2_2_5B_ti2v.json) · [Wan first/last](workflows/comfyui/video_wan2_2_14B_flf2v.json) · [Wan Fun start/end](workflows/comfyui/video_wan2_2_5B_fun_inpaint.json) |
| Control / restyle / expand video | [Wan Fun control](workflows/comfyui/video_wan2_2_5B_fun_control.json) · [VACE video-to-video](workflows/comfyui/video_wan_vace_14B_v2v.json) · [VACE reference](workflows/comfyui/video_wan_vace_14B_ref2v.json) · [VACE outpaint](workflows/comfyui/video_wan_vace_outpainting.json) |
| Make music or a variation | [ACE-Step 1.5](workflows/comfyui/audio_ace_step_1_5_split.json) · [v1 instrumental](workflows/comfyui/audio_ace_step_1_t2a_instrumentals.json) · [v1 song](workflows/comfyui/audio_ace_step_1_t2a_song.json) · [v1 audio variation](workflows/comfyui/audio_ace_step_1_m2m_editing.json) |
| Prepare / finish assets | [BiRefNet](workflows/comfyui/utility_birefnet_remove_background.json) · [Real-ESRGAN video](workflows/comfyui/utility-gan_upscaler.json) · [FILM interpolation](workflows/comfyui/utility_video_frame_interpolation.json) · [Mask operations](workflows/comfyui/basic_mask_operations_and_compositing.json) · [Product composite](workflows/comfyui/product_cutout_composite.json) |
| Estimate geometry cues | [Marigold depth](workflows/comfyui/image_marigold_v2_depth_estimation.json) · [Marigold normals](workflows/comfyui/image_marigold_v2_surface_normal_estimation.json) |

Prefer direct notebook inference? [Qwen edit](notebooks/03_qwen_image_edit.ipynb), [Wan text-to-video](notebooks/04_wan_text_to_video.ipynb), and [ACE-Step v1 music](notebooks/10_ace_step_music.ipynb) are GPU previews with preflight checks. They are separate implementations from the graphs, not output-parity claims.

## Versions, licenses, and contributions

Graph model download references are pinned to specific repository revisions, with file sizes and SHA-256 hashes. This fixes the weight references, not the full Python/CUDA environment. Models retain their own terms. No weights are redistributed. Optional VACE CausVid adapters remain bypassed because their exact weight licensing was not established.

Original notebooks/guides: [MIT](LICENSE). Imported graphs and adapted node UI records: [Comfy Org MIT notice](licenses/Comfy-Org-MIT.txt). [Source manifest](docs/source-manifest.json) · [Model manifest](docs/model-manifest.json) · [Execution receipts](docs/validation-receipt.json) · [Media credits](examples/CREDITS.md).

[Contributions welcome](CONTRIBUTING.md). Bring a useful task, public provenance, and an honest account of what ran. [More external notebooks](docs/community-workflows.md).

## More from Magic Hour

For editing and finishing: [Magic Cut](https://github.com/magichourhq/magic-cut), [Transcript Editor](https://github.com/magichourhq/magic-transcript-editor), [Effects](https://github.com/magichourhq/magic-effects), [Encoder](https://github.com/magichourhq/magic-encoder), [Upscale](https://github.com/magichourhq/magic-upscale), and [Media Grid](https://magichourhq.github.io/media-grid/). Each has its own platform/release status.

Prefer a browser workflow? [Magic Hour](https://magichour.ai/?utm_source=github&utm_medium=opensource&utm_campaign=creator_workflows) is our separate hosted image/video/audio product with its own pricing and terms. This collection runs independently of it.
