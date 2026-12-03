# Choose a starting point

No API key or Magic Hour account is needed. A Colab notebook also runs locally in Jupyter; hosted resource availability and hosted upload/download controls are separate from the local execution receipts.

| Path | Downloads/hardware | Execution evidence |
| --- | --- | --- |
| 01 storyboard, 06 masks, 08 color/LUT, 16 social crops | CPU, Pillow/NumPy, no model | Actual synthetic notebook demos |
| 02 delivery, 07 montage, 12 shots, 13 loops, 14 audio cleanup | CPU, FFmpeg/ffprobe plus notebook packages | Actual demos; changed media exports decoded |
| 05 Whisper tiny.en | CPU INT8, about 78 MB model/config/tokenizer; English-only default | Actual original synthetic narration; word/segment export |
| 09 U²-NetP removal | CPU ONNX Runtime, about 5 MB weights | Actual drawing and public-domain object photo |
| 11 Depth Anything V2 Small FP32 | CPU ONNX Runtime, about 99 MB weights | Actual drawn perspective scene |
| 15 Real-ESRGAN FP32 | CPU ONNX Runtime, about 67 MB weights; overlapping tiles | Actual small drawing and downsampled object photo |
| 17 Kokoro voiceover | CPU ONNX Runtime, about 93 MB model/voice files; NumPy 2, kokoro-onnx, eSpeak/phonemizer | Actual 24 kHz voiceover and Whisper transcription of the result |
| 18 LaMa repair | CPU ONNX Runtime, about 208 MB weights; fixed 512×512 model canvas | Actual masked removal on an original drawing; separate mask-file input run |
| 19 short video cutout | CPU ONNX Runtime/FFmpeg, reuses the 5 MB U²-NetP model; work scales with sampled frames | Actual 18-frame RGBA/mask sequences; file-input run with source audio |
| 20 audiogram, 21 word captions | CPU FFmpeg/ffprobe, libass for captions; no new model | Actual standalone and combined script/voiceover/video handoff |
| 03 Qwen edit | CUDA with native bfloat16; checks 65 GiB disk, 64 GiB available RAM | Source/interface checks; no fresh inference |
| 04 Wan 1.3B | CUDA; checks 40 GiB disk, 32 GiB available RAM | Source/interface checks; no fresh inference |
| 10 ACE-Step v1 | CUDA with native bfloat16; checks 25 GiB disk, 16 GiB available RAM | Source/interface checks; no fresh inference |
| 34 ComfyUI graphs | Recent core/frontend; separate model downloads for model graphs | Source/connection checks; no fresh runtime inference |

The notebook disk/RAM thresholds are conservative preflight choices, not measured peaks or a GPU-fit guarantee. Free Colab may not provide the needed GPU/RAM. Lower frame counts reduce activation work; they do not make an oversized model load. Native-bfloat16 notebook previews deliberately reject unsupported GPUs instead of silently changing precision.

The compact CPU model examples avoid PyTorch. They still need package installation, model cache space, working memory, and time. Start with the provided small demos. The upscaler caps the first input at one megapixel and uses 96-pixel tiles plus margins; large photos are not covered by its example timing or quality.

## Runtime versions

Earlier local CPU evidence used Python 3.12.3, Pillow 10.2.0, NumPy 1.26.4, ONNX Runtime 1.24.4, and FFmpeg 6.1.1. Notebooks 17–21 used NumPy 2.2.6 in the reused validation environment. Kokoro used kokoro-onnx 0.6.1, soundfile 0.13.1, phonemizer 3.6.0, and espeakng-loader 0.2.4. These compact paths avoid PyTorch. Their dependencies keep their own licenses, including GPL components in speech phonemization.

Transcription used faster-whisper 1.2.1, CTranslate2 4.9.1, and **PyAV 16.0.1**. A newer PyAV 19 install was incompatible with that faster-whisper path, so Notebook 05 pins the checked version. The narrated-reel handoff also exercised Notebook 05 with NumPy 2.2.6. These are execution facts, not certification of every fresh environment.

For GPU graphs, choose one active branch and start short. [Download totals](model-downloads.md) include alternatives/bypassed files and must not be read as VRAM requirements. [Model manifest](model-manifest.json) records exact download revisions, sizes, and hashes. [Validation scope](validation.md) separates source checks, CPU execution, hosted Colab, and GPU inference.
