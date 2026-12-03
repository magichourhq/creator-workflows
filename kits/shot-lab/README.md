# Shot lab

Extract useful references before spending on generation, then finish one short result.

1. Run [Notebook 12](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/12_shot_and_keyframe_pack.ipynb). The built-in six-second demo has three shots at 0, 2, and 4 seconds. For your own clip, review every scene-score candidate and adjust the threshold.
2. Keep `shots.json`, `shots.csv`, clean frame PNGs, and the contact sheet. Feed selected frames to [Notebook 01](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/01_storyboard_and_reference_sheets.ipynb) for a storyboard/reference layout.
3. Optional: inspect depth with [Notebook 11](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/11_depth_maps.ipynb), or plan a different angle with the [Qwen multi-angle graph](../../workflows/comfyui/template_qwen_multiangle.app.json). Depth is relative; generated viewpoints do not recover the true hidden object geometry.
4. For a generated transition, use the [Wan first/last-frame graph](../../workflows/comfyui/video_wan2_2_14B_flf2v.json) or [Wan Fun start/end graph](../../workflows/comfyui/video_wan2_2_5B_fun_inpaint.json). The latter's upstream “inpaint” name refers to temporal start/end conditioning here, not a painted spatial mask.
5. For an existing short clip, [Notebook 13](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/13_video_loops.ipynb) crossfades the ending into the beginning and exports a silent MP4/GIF. Check the seam repeatedly; overlapping moving objects can ghost.
6. Finish with [Notebook 02](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/02_video_delivery_pack.ipynb). Retain separate shots and their source references.

**Keep:** reviewed shot times, clean keyframes, prompts/seeds, selected clip/loop, delivery pack. **Check:** cut timing, identity/geometry across the whole shot, loop seam, duration, and audio requirements.

![Three-shot contact sheet from the actual CPU demo](../../examples/shots-demo.png)

[Watch the loop](../../examples/loop-demo.mp4) · [Loop GIF](../../examples/loop-demo.gif). The included loop comes from FFmpeg's synthetic pattern, not an AI-generation quality example.
