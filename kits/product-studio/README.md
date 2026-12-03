# Product studio

Make a reusable cutout and a small set of image exports. The full CPU preparation has execution examples; generated relighting and animation are optional previews.

**Input:** start with the [original drawn product](../../examples/product-source.png), or the [public-domain Fuji apple photograph](../../examples/fuji-apple-small.png). The photo is Scott Bauer / USDA ARS, K7602-2. [Source and credit](../../examples/CREDITS.md).

1. Run [Notebook 09](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/09_background_removal_cpu.ipynb). Set `USE_DEMO=False` and supply the sample photo or your own image. Inspect `mask.png`, `cutout.png`, and the white composite.
2. Correct edges that matter. The compact model can lose stems, holes, fine material, or shadows. It is a starting mask, not a guaranteed hand-finished matte.
3. Prepare a background with the same canvas dimensions. Load both images into [product_cutout_composite.json](../../workflows/comfyui/product_cutout_composite.json). Its mask inversion handles LoadImage's inverse-alpha output; resize/stretching is disabled.
4. For an optional generated lighting variation, try [Qwen relight](../../workflows/comfyui/image_qwen_image_edit_2509_relight.json). Compare the subject's shape, branding, and material against the original.
5. Run [Notebook 16](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/16_social_image_pack.ipynb) for vertical, square, and wide crops. Move the focal point if any crop loses important content. Keep guides separate from clean images.
6. If the source is genuinely small, compare [Notebook 15](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/15_image_upscale_cpu.ipynb)'s model result with its Lanczos baseline. Retain whichever is more faithful.

**Keep:** original image, corrected alpha, composite, three aspect ratios, recipe/settings. **Check:** alpha fringe on light/dark backgrounds, subject shape, small text, clipping at crop edges. No model promises exact identity or recovery of real missing detail.

For a distracting object in a background plate, [18 LaMa repair](https://colab.research.google.com/github/magichourhq/creator-workflows/blob/main/notebooks/18_lama_object_removal_cpu.ipynb) adds a CPU white-mask removal path. Mask the unwanted object and its shadow; inspect the generated replacement. For a short moving product, the [motion-cutout kit](../motion-cutout/README.md) exports per-frame alpha and masks.

Actual U²-NetP photo example:

![Photo, predicted mask, and white composite](../../examples/apple-removal-demo.png)

This is one public-domain object photo, not a representative segmentation benchmark. The ComfyUI composite itself has structure/source checks; its runtime was not executed here.
