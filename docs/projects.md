# Make a complete project

These sequences connect the notebooks and graphs around a finished output. Start with the CPU steps to prepare inputs, then choose model steps when you have suitable hardware. Generation graphs remain inference previews. A model export is a draft to inspect, not an automatic finished deliverable.

## Product image → clean composite → short product clip

1. Run [Notebook 09](../notebooks/09_background_removal_cpu.ipynb) on a product photo. Keep `input.png`, `mask.png`, and RGBA `cutout.png`.
2. Correct the mask in an image editor if transparent material, holes, or shadows were lost. [Notebook 06](../notebooks/06_masks_and_composites.ipynb) makes region masks; its boxes do not trace the subject.
3. Prepare a new background with the **same canvas dimensions**. Open [product_cutout_composite.json](../workflows/comfyui/product_cutout_composite.json), load the cutout and background, and queue. This original graph handles ComfyUI's inverse-alpha mask convention. It adds no shadows or lighting.
4. For a generated lighting variation, use [Qwen relight](../workflows/comfyui/image_qwen_image_edit_2509_relight.json). Keep the composited source for comparison; inspect labels, product geometry, and material color afterward.
5. Optionally animate the approved still with [Wan 2.2 5B](../workflows/comfyui/video_wan2_2_5B_ti2v.json), then finish with [Notebook 02](../notebooks/02_video_delivery_pack.ipynb).

**Final files:** transparent product asset, composite, optional generated variation/clip, poster, GIF. **Check:** alpha fringe on light/dark backgrounds, readable text, product shape, complete motion, audio. Only the CPU asset preparation is covered by an execution receipt here.

## Storyboard → edit a frame → connect two shots

1. Assemble your shot references with [Notebook 01](../notebooks/01_storyboard_and_reference_sheets.ipynb). Use the clean `panel-*.png` files rather than cutting labels out of the contact sheet.
2. Edit one panel with [Qwen](../notebooks/03_qwen_image_edit.ipynb). Change one instruction at a time and retain the source, seed, and prompt.
3. Supply compatible starting/ending images to the [Wan 2.2 first/last-frame graph](../workflows/comfyui/video_wan2_2_14B_flf2v.json).
4. If the subject jitters between frames, inspect the generation first. [FILM interpolation](../workflows/comfyui/utility_video_frame_interpolation.json) invents intermediate frames; it cannot repair inconsistent subject identity.
5. Export a preview package with Notebook 02. Keep separate shots so a failed transition can be replaced without regenerating everything.

**Check:** composition at both endpoints, plausibility between them, hands/faces/text, frame count, duration. Do not infer exact endpoint preservation from a supplied reference.

## Music sketch → still-image montage → delivery pack

1. Generate a short instrumental with [ACE-Step Notebook 10](../notebooks/10_ace_step_music.ipynb) or the [instrumental graph](../workflows/comfyui/audio_ace_step_1_t2a_instrumentals.json). The notebook uses v1; current ACE-Step 1.5 is a separate upstream implementation.
2. For vocals, write your own lyrics and use the [song graph](../workflows/comfyui/audio_ace_step_1_t2a_song.json). Listen to the entire song; written lyrics do not guarantee intelligible delivery or accurate timing.
3. To restyle your own music, try [ACE-Step music editing](../workflows/comfyui/audio_ace_step_1_m2m_editing.json). Adjust denoise strength; this graph conditions on the complete input audio and does not isolate a protected time region.
4. Upload the selected audio and a few stills to [Notebook 07](../notebooks/07_audio_reactive_montage.ipynb). Its loudness-onset detector places provisional cuts; edit the timing if it misses the musical rhythm.
5. Use Notebook 02 for a poster and GIF. Keep the WAV/FLAC master separately from the AAC social export.

**Final files:** music sketch plus recipe, `montage.mp4`, `cuts.json`, poster. **Check:** listen-through, abrupt endings, clipping, image order, cut timing. The included montage uses a synthesized click track; no generated music quality sample is claimed.

## Reference look → reusable LUT → consistent short sequence

1. Pick representative stills from your own source and reference. Match their SDR color space and exposure assumptions before [Notebook 08](../notebooks/08_color_match_and_lut.ipynb).
2. Start at low strength. Compare the source, reference, and matched preview; inspect neutrals, skin, highlights, and saturated colors.
3. Import `color-match.cube` into your editor, or use FFmpeg's `lut3d` filter. The notebook's 33-point cube approximates the full per-channel lookup.
4. Apply it to a short range first, then inspect other shots. A different scene may need a different grade. Retain the original footage and the ungraded export.

**Final files:** `.cube`, settings, source/reference/matched comparison. **Check:** clipping, banding, hue shifts, shot-to-shot consistency. This is RGB distribution matching, not an ACES/log/HDR transform.

## Image → depth/normal study → controlled generation reference

1. Use [Depth Anything V2 Small Notebook 11](../notebooks/11_depth_maps.ipynb) for a compact model path, or the [Marigold depth graph](../workflows/comfyui/image_marigold_v2_depth_estimation.json) for a different estimator.
2. Inspect foreground/background edges and transparent or reflective areas. The notebook exports raw relative predictions in `.npy`, normalized 16-bit PNG, and a colored preview.
3. Use the [Marigold surface-normal graph](../workflows/comfyui/image_marigold_v2_surface_normal_estimation.json) to study orientation cues. Normal maps are not depth maps; do not interchange them.
4. Feed a map only into a control model explicitly trained for that map format and convention. This collection does not claim arbitrary ControlNet compatibility. The colored visualization is for inspection, not a default conditioning input.

**Check:** relative depth polarity, resolution, thin objects, mirrors, surface boundaries. Neither estimator supplies calibrated camera distance or a complete 3D scene. Per-image normalization is unsuitable for pretending independently estimated video frames share one scale.

## Dialogue clip → corrected captions → shareable assets

1. Transcribe with [Whisper Notebook 05](../notebooks/05_whisper_subtitles.ipynb).
2. Listen and correct names, words, punctuation, and timing in the SRT. Keep the original audio; a readable transcript can still be wrong.
3. Upload the corrected SRT and the same clip to Notebook 02. Caption times refer to the beginning of that clip.
4. Review the burned-in result, especially first/last captions and text near edges. Retain editable SRT/VTT alongside the MP4.

**Final files:** editable captions/transcript, captioned MP4, poster, GIF. **Check:** audio/video synchronization and caption accuracy. The default English tiny.en CPU path has an actual synthetic-narration inference receipt. Hosted Colab controls and arbitrary-language/speech accuracy remain separate checks.
