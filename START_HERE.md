# Make your first useful output

Pick one path. Run its CPU demo before uploading your own work. Every notebook opens independently in Colab; a Magic Hour account, API key, or public tunnel is unnecessary.

| Your goal | First notebook | What should appear |
| --- | --- | --- |
| Write a script and hear it | [17 Kokoro voiceover](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/17_kokoro_voiceover_cpu.ipynb) | WAV voiceover and editable script |
| Remove a distracting object | [18 LaMa repair](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/18_lama_object_removal_cpu.ipynb) | Source, exact white-edit mask, generated repair |
| Make a short transparent sequence | [19 Video cutout](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/19_video_cutout_cpu.ipynb) | RGBA PNGs, lossless masks, preview MP4 |
| Extract a clean subject | [09 Background removal](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/09_background_removal_cpu.ipynb) | Source/mask/composite comparison plus transparent PNG |
| Get editable captions | [05 CPU Whisper](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/05_whisper_subtitles.ipynb) | Transcript, SRT/VTT, and word timestamps |
| Inspect a clip's shots | [12 Shot pack](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/12_shot_and_keyframe_pack.ipynb) | Three demo shots, times, representative frames, contact sheet |
| Upscale a small image | [15 CPU Real-ESRGAN](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/15_image_upscale_cpu.ipynb) | 4× result beside a Lanczos baseline |
| Make a reference grid | [01 Storyboard](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/01_storyboard_and_reference_sheets.ipynb) | Labeled sheet and clean panels |

1. Open the notebook. Read its first cell and leave `USE_DEMO=True`.
2. Run the cells in order. Allow the stated package/model downloads. CPU notebooks can still take time on a small runtime.
3. Inspect the output before downloading its ZIP. A successful export is not a quality guarantee.
4. Set `USE_DEMO=False`. Newer notebooks accept `INPUT_PATH` locally or open a one-file upload picker in Colab. Notebook-specific instructions explain any extra input, such as a color reference or audio track.
5. Keep the original input and the exported settings/manifest. Edit one control at a time and compare.

## Continue with a starter kit

- [Narrated reel](kits/narrated-reel/README.md): script → voiceover → word timestamps → waveform video → animated captions; complete local CPU handoff demonstrated.
- [Motion cutout](kits/motion-cutout/README.md): short clip → RGBA frames and editable masks → background in your editor.
- [Product studio](kits/product-studio/README.md): photo → cutout → composite → social crops, with an optional generated lighting variation.
- [Captioned dialogue](kits/captioned-dialogue/README.md): narration → editable captions → audio cleanup → delivery package.
- [Shot lab](kits/shot-lab/README.md): clip → shot references → storyboard → short loop or generated transition.
- [Music visualizer](kits/music-visualizer/README.md): your music → still-image montage, with an optional ACE-Step music sketch.

GPU generation is an optional next step. Use the [hardware guide](docs/hardware.md), pick one active graph branch, and download only its required models. The GPU graphs have source/connection checks but no fresh runtime inference receipt here. [Exact evidence](docs/validation.md) · [All notebooks and graphs](docs/catalog.json).

## Use locally

Clone the repository and open a notebook with Jupyter. Install its stated packages in your own environment; FFmpeg/ffprobe must also be on PATH for video/audio notebooks. The public notebooks contain their own setup cells, so cloning is optional in Colab. Hosted Colab upload/download controls have not been exercised by this collection's local execution receipts.

The included model files are **download references**, not redistributed weights. Graph model URLs are pinned in the manifest. The CPU depth/upscale/transcription notebooks also verify exact model hashes. [Credits and licenses](NOTICE.md).
