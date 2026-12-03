# Creator Workflows by Magic Hour

**Colab notebooks and ComfyUI workflows for making images, videos, references, and captions.**

Start with a creative task. Get the files, follow the recipe, and keep working with the tools you already use. No Magic Hour account or API key is needed. Model downloads and GPU compute have their own requirements.

This collection contains **5 notebooks and 10 ComfyUI graphs**. The graphs are selected from Comfy Org's MIT-licensed templates, with credits and a pinned source revision. The notebooks are small, original workflow wrappers. This is an early collection: CPU demos have execution receipts; GPU generation recipes are previews, with no fresh inference claim. [Exact validation scope](docs/validation.md).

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

The ComfyUI graphs are structurally checked previews. They require separately downloaded model weights and a recent ComfyUI installation. GPU memory, output quality, and generation time have not been measured for these copies. [Recipes and limitations](docs/recipes.md) · [Model downloads](docs/model-manifest.json) · [More community workflows](docs/community-workflows.md).

## First run

**Colab:** open a notebook above. The first two run a small built-in CPU demo. GPU notebooks explain their memory and disk requirements before downloading models. Read those first. Colab resources are limited and availability varies; a free runtime is not guaranteed to fit these models. The notebooks stay in the notebook interface and do not open public tunnels.

**ComfyUI:** download this repository's ZIP from **Code > Download ZIP**, or clone it. Open a graph from `workflows/comfyui/` in ComfyUI. Follow the notes in the graph, install its model files in the named folders, replace every example input with your own, and queue one short output. Some graphs use built-in subgraphs and need a current frontend. [Full setup](docs/comfyui.md).

**Whose work is this?** Magic Hour curates the collection and authors the notebooks and guides. Comfy Org and the upstream model/node authors made the underlying tools and example graphs. [Credits, versions, and changes](NOTICE.md) · [Source manifest](docs/source-manifest.json).

## A small finished workflow

Make a reference sheet → edit one image → animate it → transcribe the dialogue → export the clip, poster, and GIF. Keep prompts and seeds with each result. Change one thing at a time and compare the full output before continuing.

The included storyboard demo is generated by the CPU notebook using simple drawn shapes:

![Contact sheet produced by the included CPU notebook](examples/storyboard-demo.png)

It is a layout demo, not a sample of Qwen or Wan image quality. [Watch the CPU export demo](examples/delivery-demo.mp4).

## More tools from Magic Hour

For local editing and finishing, see [Magic Cut](https://github.com/magichourhq/magic-cut), [Magic Transcript Editor](https://github.com/magichourhq/magic-transcript-editor), [Magic Effects](https://github.com/magichourhq/magic-effects), [Magic Encoder](https://github.com/magichourhq/magic-encoder), and [Magic Upscale](https://github.com/magichourhq/magic-upscale). Each project has its own platform support and release status.

If you prefer creating in a browser, [Magic Hour](https://magichour.ai/?utm_source=github&utm_medium=opensource&utm_campaign=creator_workflows) offers image, video, and audio tools. It is a separate hosted product with its own pricing and terms. These notebooks and graphs run independently of it.

## License and contributions

Original notebooks and documentation: [MIT](LICENSE). Imported graph copyright and permission notice: [Comfy Org MIT](licenses/Comfy-Org-MIT.txt). ComfyUI, Python packages, model weights, and media retain their own licenses. No model weights are redistributed here. Optional VACE CausVid LoRAs are bypassed because their exact weight licensing was not established in this review.

Have a workflow that makes something useful? [Contributions welcome](CONTRIBUTING.md). Include public provenance and an honest description of what actually ran.
