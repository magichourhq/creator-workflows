# Narrated reel

Turn a short script into a voiceover, waveform video, and editable word-highlight captions. This complete CPU handoff was executed locally, including Kokoro and Whisper inference. The sample uses an original script and a supplied synthetic model voice.

**Start with:** [script](../../examples/kokoro-script.txt) · [voiceover WAV](../../examples/kokoro-voiceover.wav) · [actual Whisper transcript](../../examples/kokoro-transcript.txt). **Finished example:** [captioned waveform MP4](../../examples/narrated-reel-demo.mp4) · [editable ASS](../../examples/narrated-reel.ass).

1. Run [17 Kokoro voiceover](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/17_kokoro_voiceover_cpu.ipynb). Keep `voiceover.wav`, `script.txt`, and the manifest. Then edit `TEXT` with the demo disabled. Start with a few sentences; listen for pronunciation and missing words.
2. Run [05 Whisper](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/05_whisper_subtitles.ipynb) on that exact WAV. Download `transcript.json`. Correct words and times by listening; matching the written script is not proof of exact timing.
3. Run [20 Audiogram](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/20_audiogram_video.ipynb) on the same WAV. Edit the title and optionally supply cover art. Keep `audiogram.mp4` and `background.png`. The layout leaves a band above the waveform for captions.
4. Run [21 Word captions](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/21_word_highlight_captions.ipynb) with that `audiogram.mp4` and the corrected `transcript.json`. Disable its demo. In Colab, the first picker is media and the second is word timing JSON; locally use `INPUT_PATH` and `TIMINGS_PATH`.
5. Watch and listen to the full `captioned.mp4`. Inspect spelling, highlighting, pauses, first/last frames, line wrapping, waveform sync, and readability at phone size. Edit `captions.ass` in a compatible subtitle editor when needed.

**Keep:** script, original WAV, corrected word timing JSON, background artwork, clean audiogram, ASS, captioned MP4, and manifests. Do not change the audio start or speed after transcription without updating its timing. This kit defaults to English and the supplied `af_heart` voice; it does not clone a speaker or promise precise alignment. Hosted Colab controls and fresh-machine setup remain separate checks.

![Actual script-to-voiceover-to-captioned-waveform result](../../examples/narrated-reel-poster.jpg)

The demo narration lasts about 6.2 seconds. Its small-model transcript matches the words of this short script; that is one synthetic example, not a speech accuracy or naturalness benchmark. [Input/output credits](../../examples/CREDITS.md) · [Execution scope](../../docs/validation.md).
