# Captioned dialogue

Turn a short spoken clip into editable captions and a delivery package. No paid speech service or GPU is required for the default transcription path.

**Input:** [original synthesized narration](../../examples/narration-demo.wav), with its [written source](../../examples/narration-demo.txt). The voice is eSpeak NG's generic `en-us` voice, not a captured person's voice. Use your own audio/video after the demo.

1. Run [Notebook 05](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/05_whisper_subtitles.ipynb). The default is English `tiny.en` on CPU with INT8 inference. Keep SRT, VTT, TXT, TSV, and the segment/word JSON.
2. Listen and correct words, names, punctuation, and timestamps. The included demo turns “cutout” into “cut out”; even this clean synthetic input needs editorial review.
3. Try [Notebook 14](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/14_audio_cleanup.ipynb) when steady hum/noise or uneven levels need attention. Its demo deliberately adds noise to the narration. Listen for damaged consonants, pumping, and dullness afterward.
4. Inspect measured loudness. The demo targets −16 LUFS/−1.5 dBTP; its measured export was approximately −16.95 LUFS and −1.49 dBTP. The target is not an exact universal outcome.
5. Upload the corrected SRT and your video to [Notebook 02](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/02_video_delivery_pack.ipynb) to create a captioned MP4, poster, GIF, and ZIP. Subtitle times must refer to the beginning of the supplied clip.

**Keep:** original recording, corrected caption files, uncompressed audio master, delivery MP4, settings. **Check:** every word, first/last captions, sync, clipping, and actual destination preview.

For word highlights, use the corrected `transcript.json` with [21 Word captions](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/21_word_highlight_captions.ipynb). For audio without footage, [20 Audiogram](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/20_audiogram_video.ipynb) creates a vertical waveform video. The [narrated-reel kit](../narrated-reel/README.md) demonstrates their handoff and adds an optional script-to-voiceover starting point.

[Actual demo transcript](../../examples/narration-transcript.txt) · [Editable SRT](../../examples/narration-transcript.srt) · [Noisy demo audio](../../examples/audio-before.wav) · [Processed audio](../../examples/audio-after.wav).
