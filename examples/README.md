# Output gallery

These files came from actual CPU notebook runs. Original drawings, synthesized audio, and a public-domain object photo keep the inputs shareable. The receipts describe local runs, not fresh hosted Colab execution or broad quality benchmarks. [Media credits](CREDITS.md) · [Validation details](../docs/validation.md).

## Voiceover to narrated reel

[Kokoro voiceover WAV](kokoro-voiceover.wav) · [Original script](kokoro-script.txt) · [Actual Whisper transcript](kokoro-transcript.txt) · [Captioned waveform MP4](narrated-reel-demo.mp4) · [Editable ASS](narrated-reel.ass).

The [narrated-reel kit](../kits/narrated-reel/README.md) connects Notebooks 17 → 05 → 20 → 21. Actual CPU speech synthesis, transcription, and video rendering ran on the same short original script. The voice is the model's supplied `af_heart`, not a clone or captured speaker. This is one synthetic English example, not a naturalness or accuracy benchmark.

| Waveform from the eSpeak demo | Complete Kokoro narration handoff |
| --- | --- |
| [![Waveform video poster](audiogram-poster.jpg)](audiogram-demo.mp4) | [![Captioned waveform video poster](narrated-reel-poster.jpg)](narrated-reel-demo.mp4) |

Standalone [word-highlight example MP4](word-captions-demo.mp4) · [ASS file](word-captions.ass) · [actual timing JSON](narration-words.json). The small-model timings remain estimates; edit them before publication.

## Masked object removal

![Source, exact edit mask, and actual CPU LaMa result](object-removal-demo.png)

[Notebook 18](../notebooks/18_lama_object_removal_cpu.ipynb). [Original source](object-removal-source.png) · [white-edit mask](object-removal-mask.png) · [repaired PNG](object-removal-result.png). The fixed-512 model generates the selected area; pixels outside the exported mask are copied from the RGB source. Look for invented structure and residual shadows.

## Transparent motion frames

![Three actual sampled frames, predicted masks, and composites](video-cutout-demo.png)

[Notebook 19](../notebooks/19_video_cutout_cpu.ipynb) · [sequence ZIP](cutout-sequence-demo.zip) · [composite MP4](video-cutout-demo.mp4) · [motion-cutout kit](../kits/motion-cutout/README.md). Eighteen frames at 6 FPS, 3 seconds. RGBA PNGs carry alpha; the preview MP4 does not. Masks are predicted per frame, with no tracking or temporal-consistency guarantee.

## Background removal

![Photo, U²-NetP mask, and composite](apple-removal-demo.png)

[Notebook 09](../notebooks/09_background_removal_cpu.ipynb) on the [resized source photo](fuji-apple-small.png). Scott Bauer / USDA ARS, K7602-2, public domain. The compact model may lose thin objects or shadows. A second example uses an [original drawn bottle](background-removal-demo.png).

## Image upscaling

![Lanczos versus Real-ESRGAN](apple-upscale-demo.png)

[Notebook 15](../notebooks/15_image_upscale_cpu.ipynb) on a deliberately downsampled photo. Both versions start from the same [low-resolution input](fuji-apple-low-res.png). This is an inference comparison, not proof of recovered real texture. [Original-drawing comparison](upscale-demo.png).

## Relative depth

![Drawn scene and predicted relative depth](depth-demo.png)

[Notebook 11](../notebooks/11_depth_maps.ipynb), Depth Anything V2 Small FP32 ONNX. Brighter generally means nearer. The colored view is a visualization; raw/16-bit exports are separate. The model was not given the shapes' true distances.

## Shot references

![Contact sheet from three synthetic shots](shots-demo.png)

[Notebook 12](../notebooks/12_shot_and_keyframe_pack.ipynb) found the demo's boundaries at 0, 2, and 4 seconds. Real footage needs review of the candidate cuts.

## Social crops

![Vertical, square, and wide image guides](social-demo.png)

[Notebook 16](../notebooks/16_social_image_pack.ipynb). The clean files contain no guide overlay; this contact sheet shows the separate planning guides.

## Color and masks

![Source, reference, and RGB statistical match](color-match-demo.png)

[Notebook 08](../notebooks/08_color_match_and_lut.ipynb) also exports a `.cube` LUT. The statistical match can shift unwanted colors; inspect your footage. [Notebook 06 mask/composite output](masks-demo.png).

## Transcription and audio

[Original synthesized narration](narration-demo.wav) · [Written source](narration-demo.txt) · [Actual Whisper transcript](narration-transcript.txt) · [Editable SRT](narration-transcript.srt).

[Notebook 05](../notebooks/05_whisper_subtitles.ipynb) uses tiny.en CPU INT8. It transcribes “cutout” as “cut out” in this sample. Correct the text and timing before using captions.

![Audio waveform comparison](audio-cleanup-demo.png)

[Notebook 14](../notebooks/14_audio_cleanup.ipynb): [synthetically noisy input](audio-before.wav) → [filtered/normalized result](audio-after.wav). Listen to both. A waveform or loudness target cannot establish speech quality.

## Motion and delivery

[Audio-reactive montage MP4](montage-demo.mp4) · [Poster](montage-poster.jpg). [Notebook 07](../notebooks/07_audio_reactive_montage.ipynb) uses synthesized clicks and original stills.

![Silent crossfaded loop from a synthetic video pattern](loop-demo.gif)

[Loop MP4](loop-demo.mp4) · [First/last comparison](loop-boundary.png). [Notebook 13](../notebooks/13_video_loops.ipynb), no generated video or sound.

[Captioned delivery MP4](delivery-demo.mp4) · [Poster](delivery-poster.jpg) · [GIF](delivery-preview.gif). [Notebook 02](../notebooks/02_video_delivery_pack.ipynb) uses an FFmpeg pattern/tone and synthetic captions.

![Original drawn storyboard reference sheet](storyboard-demo.png)

[Notebook 01](../notebooks/01_storyboard_and_reference_sheets.ipynb). This is a layout demo, not generative-image output.
