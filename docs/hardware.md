# Choose a starting point

No API key or Magic Hour account is needed. A Colab notebook is also a normal notebook you can run locally; hosted Colab resource availability is separate from whether the file opens.

| Path | Downloads and hardware | Execution evidence here |
| --- | --- | --- |
| 01 Storyboard, 06 masks, 08 color/LUT | CPU; Pillow/NumPy, no model | Built-in synthetic demos executed locally |
| 02 delivery, 07 montage | CPU; FFmpeg, Pillow, NumPy for montage | Built-in video/audio demos executed and MP4 decoded |
| 09 U²-NetP removal | CPU; ONNX Runtime and about 5 MB model | Actual model inference on the synthetic product drawing |
| 11 Depth Anything V2 Small | CPU or CUDA; notebook checks 5 GiB disk and 4 GiB available RAM | Source/interface and syntax checked; inference not run |
| 05 Whisper | CPU or CUDA; model download and FFmpeg | Source/interface checked; transcription not run |
| 03 Qwen edit | CUDA with native bfloat16; notebook checks 65 GiB disk and 64 GiB available RAM | GPU preview |
| 04 Wan 1.3B | CUDA; notebook checks 40 GiB disk and 32 GiB available RAM | GPU preview |
| 10 ACE-Step v1 | CUDA with native bfloat16; notebook checks 25 GiB disk and 16 GiB available RAM | GPU preview |
| ComfyUI model graphs | Models and recent ComfyUI/frontend; size and GPU memory vary | Structure and source checks only |
| ComfyUI masks/product composite | Core nodes, no model | Structure checked; CPU notebook analogue run, ComfyUI runtime not run |

The disk/RAM numbers are conservative **notebook preflight thresholds**, not measured peak requirements or a GPU fit guarantee. Other applications, package caches, dtype, offloading, image size, and frame count change the result. A free Colab session may not provide a suitable runtime. Native bfloat16 previews deliberately reject unsupported GPUs rather than silently changing model precision.

For a first GPU attempt: choose one graph, download only its active branch's models, use one short input, and save the exact model and runtime versions. Lowering frame count helps activation memory; it does not make an oversized model load. Avoid installing every model or optional branch in the collection.

Models are downloaded separately under their own terms. Most graph links point at upstream `main`; metadata revisions are recorded in [model-manifest.json](model-manifest.json). Replace `resolve/main/` with the recorded revision when you need a fixed download. The pinned graph snapshot is not a complete reproducible Python/CUDA environment.
