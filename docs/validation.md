# What actually ran

Current expansion: December 2, 2026 Pacific. Earlier receipts retain their original UTC/Pacific dates. The collection has **21 notebooks and 34 graphs**. Eighteen notebook CPU demos have local Jupyter execution receipts; the three GPU notebooks and all ComfyUI runtime paths remain inference previews.

| Artifact | Completed check | Limit |
| --- | --- | --- |
| All 21 notebooks | Notebook schema, every code-cell syntax, cleared outputs/counts | Hosted Colab upload/download controls and complete fresh-machine installs untested |
| 01 storyboard | Six clean panels, labeled sheet, ZIP; visual inspection | Synthetic shapes; arbitrary grid splitting outside demo receipt |
| 02 delivery | Captioned H.264/yuv420p + AAC MP4, poster, GIF, ZIP; full decode | SDR pattern/tone, not arbitrary codecs/HDR |
| 05 transcription | Actual tiny.en CPU INT8 inference on original eSpeak narration, SRT/VTT/TXT/TSV and word/segment JSON | English default; transcription needs correction; no broad speech benchmark |
| 06 masks | Hard/soft/inverted masks, RGBA, composite and ZIP | User-defined boxes, not automatic segmentation |
| 07 montage | 8-second H.264/yuv420p + AAC export, cuts, poster, ZIP; full decode | Synthetic clicks/stills; loudness onsets are not verified musical beats |
| 08 color/LUT | Actual RGB-match demo; exported 33-point cube consumed by FFmpeg | Synthetic comparison mean/max difference 1.49/14 pixel levels versus the full table; no HDR/log claim |
| 09 background removal | Actual U²-NetP on original drawing and public-domain Fuji apple photo; checksum matched; masks/alpha/comparisons inspected | Two bounded examples, no broad segmentation benchmark |
| 11 depth | Actual Small FP32 ONNX inference; raw/16-bit/color exports inspected | Drawn scene; relative inverse depth; contain/pad preprocessing differs from upstream resize |
| 12 shots | Actual synthetic 6-second clip; expected candidate boundaries at 0/2/4s; keyframes/contact sheet/CSV/JSON | Large-change detector, no semantic scene understanding |
| 13 loop | Actual silent crossfaded MP4/GIF, first/last comparison; full decode | Synthetic pattern; crossfade can ghost and does not prove continuous real motion |
| 14 audio cleanup | Actual noisy-narration demo; two-pass processing, WAVs, measured loudness and waveform exports | Target −16 LUFS/−1.5 dBTP; measured output about −16.95 LUFS/−1.49 dBTP; listen for speech damage |
| 15 upscale | Actual FP32 ONNX tiled 4× inference on small drawing and downsampled public-domain object photo; Lanczos comparisons | Detail can be invented; no large-photo or cross-platform benchmark |
| 16 social framing | Actual vertical/square/wide exports, separate guides, sheet, manifest | Chosen-point static cropping, no subject detection or platform-overlay guarantee |
| 17 voiceover | Actual Kokoro v1.0 quantized ONNX CPU synthesis, 24 kHz PCM WAV, script/settings; result transcribed with Notebook 05 | Supplied synthetic `af_heart` voice; one short English script, no naturalness benchmark or cloning |
| 18 object removal | Actual recommended LaMa FP32 ONNX CPU inference; original drawing, binary mask and repaired image; separate mask-file input run | Fixed-512 model canvas; invented texture/structure; source RGB pixels outside mask checked unchanged |
| 19 video cutout | Actual 18-frame/6-FPS CPU segmentation, RGBA and lossless-mask sequences, matte/composite MP4s; separate local video-with-audio input run | Independent frames without tracking; no real-footage temporal-matting benchmark; MP4 previews have no alpha |
| 20 audiogram | Actual vertical waveform H.264/AAC MP4/poster/artwork on eSpeak and Kokoro narration | Waveform is audio visualization, not beats; audio converted to mono and re-encoded |
| 21 word captions | Actual ASS/JSON and libass-rendered MP4 on synthetic narration; video-input handoff from Notebook 20 also executed | Existing approximate word times; no forced alignment; spelling/timing/line wrapping require review |
| 03 Qwen, 04 Wan, 10 ACE-Step v1 | Pinned source/model references, interfaces and syntax | No fresh GPU inference, fit, output-quality or timing measurements |
| 34 graphs | 1,003 connection checks through subgraphs including origin/target ports; all 106 backend node identifiers found in pinned ComfyUI source; no API-node paths | Frontend notes/primitives excluded from backend identifier count; no fresh frontend/runtime import or GPU generation |
| 66 graph model binaries | Revision-pinned metadata URLs, file sizes and published LFS SHA-256; all 66 HEAD requests returned 200 across the retained checks | 56 earlier checks reused, 10 new checks added; graph weights not downloaded; metadata/hash availability does not prove runtime/quality or every downstream right |

The source snapshot is ComfyUI `84cae57637451eb1f5001605fb502ea823167b80`. Graph templates come from the pinned MIT source recorded in [source-manifest.json](source-manifest.json). The original product-composite graph has standard core-node wiring and adapted MIT node UI records. Its CPU analogue does not substitute for a ComfyUI runtime execution receipt.

## Reproduce

Open a CPU notebook and run every cell with its demo enabled. For local Jupyter, install its stated dependencies; FFmpeg/ffprobe must be on PATH where used. Newer notebooks export manifests with input/model/output hashes, parameters, sizes and package versions. No weights go into their output ZIPs.

The actual model downloads used by CPU runs are pinned and checked. Graph download references are also pinned, but the full runtime/CUDA environment is not locked. Some upstream prose notes name extra alternatives. [Hardware](hardware.md) · [Download footprints](model-downloads.md).

The supplied real-photo examples are a [public-domain USDA image with credits](../examples/CREDITS.md). Other demos are original shapes, patterns, or synthesized narration. No customer input or production logs were used. These are bounded execution examples, not representative quality studies or performance claims.

The [narrated-reel kit](../kits/narrated-reel/README.md) ran its full script → Kokoro WAV → Whisper JSON → audiogram → animated-caption MP4 handoff. The resulting script lasts about 6.2 seconds; its Whisper transcript matches this script's words. That single example does not establish general speech accuracy, naturalness, or precise word timing. Video exports were fully decoded, sequences and ZIP contents inspected, and representative posters/comparisons visually inspected. These checks do not substitute for listening to your own output or reviewing a full real-footage matte.

## Provenance and changes

[Validation receipt](validation-receipt.json), [source manifest](source-manifest.json), and [model manifest](model-manifest.json) identify the exact artifacts and checks. New source hashes need a relevant new check before inheriting an execution label. VACE CausVid adapters stay bypassed; the reference-to-video baseline uses documented 32-step/CFG-5 settings without a quality-parity claim. Klein VAE/encoder links use the Klein model family; byte parity with the old dev-repack VAE is not claimed.

Contribute a useful inference receipt with exact graph/notebook hash, models, runtime/frontend versions, GPU/RAM, input rights, settings, and resulting usable output. Keep personal media, tokens, private logs, and arbitrary environment dumps out of public reports.
