---
name: to-image
description: Turn a creative brief into one copy-ready image generation prompt and separate image settings. Use for prompt writing with the portrait, dnd, yt, or mobile preset, including the dnd ch and dnd art variants.
---

# To Image

## Resolve the brief and preset

Accept a creative brief with one optional preset and one optional named variant of that preset. Use `portrait` when the user gives no preset. An unqualified `dnd` uses its base settings. If the user names an unsupported preset or variant, name the supported choices and ask which to use. Treat preset names in the scene description as content unless they select a preset.

Apply the selected preset's defaults, then the variant's adjustments, then the user's explicit instructions. If the user supplies pixel dimensions, use the matching aspect ratio when none is supplied. When an aspect override makes a preset's target size incompatible, drop that target unless the user supplies a compatible replacement. Clarify a consequential contradiction or missing detail only when the prompt would otherwise depend on guessing the user's intent.

## Preset catalog

Each preset supplies high-level defaults. A named variant inherits its preset and adds only its own adjustments. Derive all scene details from the creative brief and any references supplied for that request.

- **`portrait`** — Realistic, 16:9 landscape, first-person through the observer's eyes. Start at eye level with a 35 mm-equivalent lens and moderate depth of field.
- **`dnd`** — Realistic 4:3 landscape tabletop art. Choose a camera and viewpoint that serve the brief. Consider 28–35 mm equivalent for scenery or a party, 50 mm equivalent for one character, and overhead when the requested composition calls for it. In either named variant, omit all visible writing by default, including lettering, labels, signs, and watermarks. Include only writing explicitly requested.
  - **`ch`** — Make the character the focal subject. Use a natural pose drawn from context, honor the requested viewpoint, and incorporate available references as directed.
  - **`art`** — Compose a scene overview or background illustration. State the requested viewpoint explicitly, with eye level as the default. Incorporate available references as directed.
- **`yt`** — Standard video thumbnail, 16:9 landscape, target 3840 × 2160 px. Establish a clear focal subject and high contrast at thumbnail size. Make any requested text readable at that size. [YouTube Help design reference](https://support.google.com/youtube/answer/72431).
- **`mobile`** — 9:16 vertical still image, target 1080 × 1920 px. Keep key content clear of likely interface overlays. Apply the composition guidance to still images as a design reference. [TikTok video ad design guide](https://ads.tiktok.com/business/en/guides/video-advertising-guide).

## Write and return the prompt

Describe the subject, setting, action, point of view, framing, light, and style as relevant. Use concrete visual language grounded in the brief, preserve its focal details, and state requested visible text exactly when supplied. Apply the resolved composition and writing constraints in the prompt itself. Express framing without generator-specific syntax so the result travels across tools.

Use only references supplied for this request that are accessible under the applicable [access boundaries](../init/references/boundary-contract.md). Draw relevant visual details from supplied text or linked lore. For each relevant image reference, identify the image and the aspects to preserve or adapt. If a reference is unavailable, state that separately and proceed from the brief if sufficient. Ask for the missing reference when it is essential to the result.

Return one copy-ready prompt in a single plain-text code block. After it, put the aspect ratio and orientation on one settings line, with target pixel dimensions where specified. Keep any necessary reference-access note outside the copyable prompt. This workflow ends with the prompt and settings.
