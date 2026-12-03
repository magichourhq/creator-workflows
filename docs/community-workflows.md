# More community workflows

These are external projects, credited to their authors. They are useful places to explore beyond the native-node starter graphs in this repository. They have not been run or certified as complete environments by this collection. Follow the source's exact node versions, model cards, and installation instructions. Code licensing does not establish the terms of every checkpoint or input asset.

## WanVideoWrapper examples

[Kijai's WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) publishes Apache-2.0 code and a large example-workflow collection. The following paths were checked at revision `a7439db30bed0c5b5fa437d77ae8a7bb220dfd00`:

| Task | Official example | What to check before trying |
| --- | --- | --- |
| Extend/animate an image using PUSA | [PUSA I2V](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_2_1_14B_pusa_I2V_example_01.json) | Exact Wan/PUSA weights and wrapper/node versions. |
| Work with VACE control inputs | [VACE 1.3B examples](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_1_3B_VACE_examples_03.json) | Preprocessed control input and mask semantics; optional adapters have separate terms. |
| Animate a portrait from speech | [FantasyTalking](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_2_1_14B_I2V_FantasyTalking_example_01.json) | Portrait/speech rights, preprocessing, and all model dependencies. |
| Drive portrait animation | [FantasyPortrait](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_2_1_14B_I2V_FantasyPortrait_example_01.json) | Required driving inputs and model terms. |
| Explore longer speech-driven clips | [InfiniteTalk](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_2_1_14B_I2V_InfiniteTalk_example_03.json) | Audio preprocessing, model provenance, synchronization over the whole clip. |
| Animate a character from motion | [WanAnimate](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_WanAnimate_example_01.json) · [Preprocessing](https://github.com/kijai/ComfyUI-WanVideoWrapper/blob/a7439db30bed0c5b5fa437d77ae8a7bb220dfd00/example_workflows/wanvideo_WanAnimate_preprocess_example_02.json) | Prepare pose/face/mask inputs first. A raw video does not substitute for every required control input. |

For a shorter dependency list, start with this repository's native Wan graph before adding a wrapper pack.

## Other projects

- [Ditto Talking Head, Ant Group](https://github.com/antgroup/ditto-talkinghead): talking-head research implementation. The code is Apache-2.0; review checkpoint and preprocessing dependencies independently. The upstream repository documents its own environment and Colab example.
- [Dynamic subtitles, Rahul Sharma](https://github.com/rahulsiiitm/magic-hour-subtitles): a public MIT-licensed community project with an existing notebook and editable caption styles. Authored and maintained by its repository owner. [Original notebook](https://colab.research.google.com/github/rahulsiiitm/magic-hour-subtitles/blob/main/notebooks/Magic_Hour_Dynamic_Subtitles_Demo.ipynb).

These links are references, not bundled copies or statements of affiliation, maintenance ownership, commercial clearance, or fresh execution by Magic Hour.
