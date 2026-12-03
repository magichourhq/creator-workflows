# Music visualizer

Make a short still-image montage using your own music, or start with an optional generated sketch.

1. For the CPU demo, open [Notebook 07](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/07_audio_reactive_montage.ipynb) and run it with its synthesized click track and drawn stills. Then upload your own audio and ordered images.
2. Review `cuts.json`. The detector follows positive changes in RMS energy, not a musical beat/downbeat model. Sustained or compressed music may need manual edits.
3. Optional: sketch original music with the [ACE-Step 1.5 split-model graph](../../workflows/comfyui/audio_ace_step_1_5_split.json). It is a newer, separate path from [Notebook 10](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/10_ace_step_music.ipynb), which uses ACE-Step v1. Neither has fresh GPU inference evidence here.
4. For a variation of your own audio, the [v1 music-to-music graph](../../workflows/comfyui/audio_ace_step_1_m2m_editing.json) conditions on the complete clip. It has no protected time-region mask.
5. Compare the full montage and audio. Use [Notebook 02](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/02_video_delivery_pack.ipynb) for a poster/GIF, or [Notebook 13](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/13_video_loops.ipynb) for a separate **silent** loop. Keep the audio master separately.

**Keep:** licensed/original source music, selected stills, edit times, music recipe, montage MP4, poster. **Check:** listen-through, abrupt endings, clipping, image order, edit rhythm, rights in every input.

[Actual CPU montage demo](../../examples/montage-demo.mp4). It uses synthesized clicks, not generated music.
