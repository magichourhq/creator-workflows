# Creator Workflows by Magic Hour

**Colab notebooks and ComfyUI workflows for making images, videos, music, references, and captions.**

Start with a creative task. Get the files, follow the recipe, and keep working with the tools you already use. No Magic Hour account or API key is needed. Model downloads and GPU compute have their own requirements.

This collection contains **11 notebooks and 20 ComfyUI graphs**. Nineteen graphs are selected from Comfy Org's MIT-licensed templates, with credits and a pinned source revision; one is a small original product-compositing pipeline. The notebooks are small, original workflow wrappers. This is an early collection: CPU demos have execution receipts; GPU generation recipes are previews, with no fresh inference claim. [Exact validation scope](docs/validation.md).

## Pick something to make

| I want to… | Start here | What I get |
| --- | --- | --- |
| Make or split a storyboard/reference grid | [Open notebook](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/01_storyboard_and_reference_sheets.ipynb) · [Browser tool](https://magichourhq.github.io/media-grid/) | Labeled sheet, separate panels, ZIP. CPU demo included. |
| Finish a short clip for sharing | [Open notebook](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/02_video_delivery_pack.ipynb) | MP4, poster, GIF, optional burned-in SRT, ZIP. CPU demo included. |
| Edit an image with instructions | [Qwen Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/03_qwen_image_edit.ipynb) · [ComfyUI graph](workflows/comfyui/image_qwen_image_edit_2511.json) | Edited image and saved prompt/seed. GPU preview. |
| Generate a short shot from text | [Wan Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/04_wan_text_to_video.ipynb) | Silent MP4 and generation settings. GPU preview. |
| Turn speech into editable subtitles | [Whisper Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/05_whisper_subtitles.ipynb) | SRT, VTT, TXT, TSV, JSON. Model-run preview. |
| Generate an image locally | [FLUX.1 Schnell](workflows/comfyui/flux_schnell_full_text_to_image.json) · [Qwen Image](workflows/comfyui/image_qwen_image.json) | An image generated in ComfyUI. |
| Break an image into layers | [Qwen Image Layered](workflows/comfyui/image_qwen_image_layered.json) | Generated layer images to inspect and assemble. |
| Animate an image | [Wan 2.2 5B](workflows/comfyui/video_wan2_2_5B_ti2v.json) | A short video from an input frame and prompt. |
| Connect a first and last frame | [Wan 2.2 transition](workflows/comfyui/video_wan2_2_14B_flf2v.json) | A video transition between two supplied frames. |
| Restyle video while keeping its structure | [Wan VACE video-to-video](workflows/comfyui/video_wan_vace_14B_v2v.json) | Video conditioned on source edges and references. |
| Expand the frame around a video | [Wan VACE outpaint](workflows/comfyui/video_wan_vace_outpainting.json) | Generated content outside the original frame. |
| Remove an image background | [BiRefNet](workflows/comfyui/utility_birefnet_remove_background.json) | A mask and an image with alpha. |
| Upscale a video | [Real-ESRGAN](workflows/comfyui/utility-gan_upscaler.json) | A larger video. Inspect faces, texture, and audio afterward. |
| Make background-removal assets on CPU | [U²-NetP Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/09_background_removal_cpu.ipynb) | Actual model-run demo; mask, alpha PNG, white composite. |
| Prepare a mask or composite a product | [Mask Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/06_masks_and_composites.ipynb) · [Product composite graph](workflows/comfyui/product_cutout_composite.json) · [Mask operations](workflows/comfyui/basic_mask_operations_and_compositing.json) | Region masks, soft edges, transparent assets, new-background composite. |
| Match a color look and export a LUT | [Color Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/08_color_match_and_lut.ipynb) | Before/reference/after PNGs and a `.cube` LUT. CPU demo executed. |
| Cut a still-image montage to audio onsets | [Montage Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/07_audio_reactive_montage.ipynb) | MP4, editable cut times, poster. CPU demo executed. |
| Sketch music or a song | [ACE-Step Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/10_ace_step_music.ipynb) · [Instrumental graph](workflows/comfyui/audio_ace_step_1_t2a_instrumentals.json) · [Lyrics graph](workflows/comfyui/audio_ace_step_1_t2a_song.json) | Audio and recipe. GPU preview. |
| Restyle my own music | [ACE-Step music editing](workflows/comfyui/audio_ace_step_1_m2m_editing.json) | Audio-conditioned music variation. GPU preview. |
| Estimate depth or surface orientation | [Depth Small Colab](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/11_depth_maps.ipynb) · [Marigold depth](workflows/comfyui/image_marigold_v2_depth_estimation.json) · [Marigold normals](workflows/comfyui/image_marigold_v2_surface_normal_estimation.json) | Relative maps for inspection and compatible control models. Model-run previews. |
| Change the lighting of an image | [Qwen relight](workflows/comfyui/image_qwen_image_edit_2509_relight.json) | Generated lighting variation. GPU preview. |
| Add intermediate video frames | [FILM interpolation](workflows/comfyui/utility_video_frame_interpolation.json) | Smoother or retimed motion. Model-run preview. |
| Generate video guided by a reference | [Wan VACE reference-to-video](workflows/comfyui/video_wan_vace_14B_ref2v.json) | Reference-conditioned video, separate 1.3B/14B branches. GPU preview. |

The ComfyUI graphs are structurally checked previews. Model graphs require separately downloaded weights; masks/compositing need no model. All need a recent ComfyUI installation. GPU memory, output quality, and generation time have not been measured for these copies. [Recipes and limitations](docs/recipes.md) · [Model downloads](docs/model-manifest.json) · [More community workflows](docs/community-workflows.md).

**Want a complete result?** Follow one of [six project walkthroughs](docs/projects.md): product clip, storyboard transition, music montage, reusable color look, depth study, or captioned dialogue. [Choose hardware](docs/hardware.md) · [Searchable artifact catalog](docs/catalog.json).

## First run

**Colab:** open a notebook above. Notebooks 01, 02, and 06–09 run built-in CPU demos. Notebook 09 includes a real compact model inference. GPU notebooks explain their memory and disk requirements before downloading models. Read those first. Colab resources are limited and availability varies; a free runtime is not guaranteed to fit these models. The notebooks stay in the notebook interface and do not open public tunnels.

**ComfyUI:** download this repository's ZIP from **Code > Download ZIP**, or clone it. Open a graph from `workflows/comfyui/` in ComfyUI. Follow the notes in the graph, install its model files in the named folders, replace every example input with your own, and queue one short output. Some graphs use built-in subgraphs and need a current frontend. [Full setup](docs/comfyui.md).

**Whose work is this?** Magic Hour authors the notebooks, guides, and product-compositing wiring. Comfy Org and the upstream model/node authors made the underlying tools and imported example graphs. [Credits, versions, and changes](NOTICE.md) · [Source manifest](docs/source-manifest.json).

## A small finished workflow

Make a reference sheet → edit one image → animate it → transcribe the dialogue → export the clip, poster, and GIF. Keep prompts and seeds with each result. Change one thing at a time and compare the full output before continuing.

The included storyboard demo is generated by the CPU notebook using simple drawn shapes:

![Contact sheet produced by the included CPU notebook](examples/storyboard-demo.png)

It is a layout demo, not a sample of Qwen or Wan image quality. [Watch the CPU export demo](examples/delivery-demo.mp4).

## More CPU examples

Actual U²-NetP inference on an original synthetic product drawing: input → predicted mask → white-background composite. This is a reproducibility demo, not a photo-quality benchmark.

![Actual compact-model background-removal demo](examples/background-removal-demo.png)

Source → reference → statistical color match, with a reusable LUT:

![Color-match CPU notebook output](examples/color-match-demo.png)

[Watch the audio-reactive montage demo](examples/montage-demo.mp4), made with original stills and synthesized clicks.

## More tools from Magic Hour

For local editing and finishing, see [Magic Cut](https://github.com/magichourhq/magic-cut), [Magic Transcript Editor](https://github.com/magichourhq/magic-transcript-editor), [Magic Effects](https://github.com/magichourhq/magic-effects), [Magic Encoder](https://github.com/magichourhq/magic-encoder), and [Magic Upscale](https://github.com/magichourhq/magic-upscale). Each project has its own platform support and release status.

If you prefer creating in a browser, [Magic Hour](https://magichour.ai/?utm_source=github&utm_medium=opensource&utm_campaign=creator_workflows) offers image, video, and audio tools. It is a separate hosted product with its own pricing and terms. These notebooks and graphs run independently of it.

## License and contributions

Original notebooks and documentation: [MIT](LICENSE). Imported graph copyright and permission notice: [Comfy Org MIT](licenses/Comfy-Org-MIT.txt). ComfyUI, Python packages, model weights, and media retain their own licenses. No model weights are redistributed here. Optional VACE CausVid LoRAs are bypassed because their exact weight licensing was not established in this review.

Have a workflow that makes something useful? [Contributions welcome](CONTRIBUTING.md). Include public provenance and an honest description of what actually ran.
