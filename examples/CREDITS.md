# Example media credits

Most examples are original Magic Hour synthetic shapes, FFmpeg patterns, or synthesized narration, covered by the repository MIT license. They contain no customer media or captured person's voice. `narration-demo.wav` was synthesized from the included original text with eSpeak NG's `en-us` voice.

## Voiceover, repair, and motion examples

- `kokoro-script.txt` is an original short script. `kokoro-voiceover.wav` is actual CPU Kokoro v1.0 ONNX synthesis using the model's supplied `af_heart` voice, not a cloned or captured speaker. Model/voice files declare Apache-2.0 and are not redistributed. `kokoro-transcript.txt` and `kokoro-words.json` are actual tiny.en Whisper results on that audio.
- `narration-words.json` is the actual Notebook 05 timestamp export for the original eSpeak narration. Like its SRT, it contains small-model recognition/timing errors.
- `object-removal-source.png` is an original drawn vase/table scene. `object-removal-mask.png` selects the vase and shadow. `object-removal-result.png` and `object-removal-demo.png` contain actual LaMa repair and a source/mask/result comparison.
- `video-cutout-demo.png`, `video-cutout-demo.mp4`, and `cutout-sequence-demo.zip` come from actual per-frame U²-NetP inference on an original moving-bottle drawing. The ZIP contains original source frames/clip, masks, RGBA frames, composites, and settings. It has no weights or customer input.
- `audiogram-demo.mp4`/`audiogram-poster.jpg` visualize the original eSpeak narration with original artwork. `word-captions-demo.mp4`/`word-captions-poster.jpg` and `word-captions.ass` render its actual estimated word timestamps.
- `narrated-reel-demo.mp4`/`narrated-reel-poster.jpg` and `narrated-reel.ass` demonstrate the complete Kokoro → Whisper → audiogram → caption renderer handoff, using the original script and supplied synthetic voice.

Generated model output is identified as such. The repository's MIT grant covers its original wrappers and artwork; underlying models, dependencies, and any third-party source material retain their own terms. These bounded examples are not representative quality, speech accuracy, or temporal-matting benchmarks.

## Public-domain photograph

**Fuji apple**, Scott Bauer, USDA Agricultural Research Service, image ID **K7602-2**. [Source and public-domain record](https://commons.wikimedia.org/wiki/File:Fuji_apple.jpg), [USDA source record](https://www.ars.usda.gov/oc/images/photos/k7602-2/). The Wikimedia file record identifies the photograph as public domain because it originated with USDA ARS.

- `fuji-apple-source.jpg`: source photograph.
- `fuji-apple-small.png`, `fuji-apple-low-res.png`: resized/re-encoded by Magic Hour.
- `apple-removal-demo.png`: U²-NetP mask and white-background comparison, assembled by Magic Hour.
- `apple-upscale-demo.png`: Lanczos/Real-ESRGAN comparison from a downsampled copy, assembled by Magic Hour.

The photographer and USDA do not endorse Magic Hour or these models. These examples demonstrate one object photo, not broad photo quality. Original government material remains public domain; the root MIT license covers Magic Hour's original code/artwork, not ownership of that source photo. Model weights retain their own upstream notices and are not included here.
