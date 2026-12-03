# Motion cutout

Take a short clip into an editor as transparent frames with editable masks. This CPU path segments sampled frames independently; it has no tracking or temporal consistency model.

**Try the files first:** [RGBA/mask sequence ZIP](../../examples/cutout-sequence-demo.zip) · [composite preview MP4](../../examples/video-cutout-demo.mp4). The original moving-bottle example has 18 frames at 6 FPS, lasting 3 seconds. The ZIP includes the source clip, lossless masks, transparent PNGs, composites, and `sequence.json`.

1. Open [19 Video cutout](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/19_video_cutout_cpu.ipynb) and run its built-in demo. Inspect `comparison.png` and play `composite-preview.mp4`.
2. Disable the demo and supply your clip. Start with 3 seconds at low FPS; choose width and a background that makes edge errors obvious. Increase the duration, FPS, or width only after checking a small run.
3. Download the ZIP. Import `rgba/00001.png` as an image sequence at the FPS in `sequence.json`. PNGs carry alpha. The convenience `matte-preview.mp4` is lossy grayscale; use `masks/*.png` for corrections.
4. Put the sequence above a new background in your editor. Inspect the entire motion against both light and dark backgrounds. Correct hair, holes, transparent material, residual shadows, and frame-to-frame edge changes.
5. Bring in the original audio separately and check synchronization. The notebook's composite preview also clips/re-encodes available source audio. Its PNG sequence has no sound. A local file-input run with audio exercised that preview path.

**Keep:** original clip, `sequence.json`, RGBA frames, lossless masks, source audio, and manifest. The preview uses H.264 without alpha; it is not a transparent-video export. The model is U²-NetP, the compact image-segmentation baseline from Notebook 09, applied per frame. Expect limitations on real hair, motion blur, and fine edges.

![Three sampled frames, masks, and composites from the actual run](../../examples/video-cutout-demo.png)

The supplied drawing is a simple shareable example, not a real-footage matting benchmark. [Credits](../../examples/CREDITS.md) · [Execution scope](../../docs/validation.md).
