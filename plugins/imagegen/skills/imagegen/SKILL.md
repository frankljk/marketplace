---
name: imagegen
description: "Generate or edit raster images when the task benefits from AI-created bitmap visuals such as photos, illustrations, textures, sprites, mockups, or transparent-background cutouts. Use when the user asks to create a brand-new image, transform an existing image, or derive visual variants from references, and the output should be a bitmap asset rather than repo-native code or vector. Do not use when the task is better handled by editing existing SVG/vector/code-native assets, extending an established icon or logo system, or building the visual directly in HTML/CSS/canvas."
version: "1.0.0"
license: Apache-2.0
---

# Image Generation Skill

Generates or edits images for the current project (for example website assets, game assets, UI mockups, product mockups, wireframes, logo design, photorealistic images, or infographics).

## Tool

Use the built-in `ImageGen` tool for image generation. It accepts:
- `name`: filename for the generated image
- `prompt`: detailed image description
- `size`: one of the supported aspect ratios (default `1024x1024`)

Supported sizes:
- `1024x1024` (1:1), `1536x1024` (3:2), `1024x1536` (2:3)
- `768x1024` (3:4), `1024x768` (4:3), `1024x1280` (4:5)
- `1280x1024` (5:4), `1024x1792` (9:16), `1792x1024` (16:9)
- `2560x1080` (21:9)

## Save-path policy

- Generated images are exported to the specified file path.
- After generation, move or copy the image into the project's asset directory before referencing it.
- Save-path precedence:
  1. If the user names a destination, save there.
  2. If the image is meant for the current project, save into the workspace's asset directory (e.g. `src/assets/`, `public/images/`).
  3. If the image is only for preview, render it inline.
- Never leave a project-referenced asset at a temporary path.
- Do not overwrite an existing asset unless the user explicitly asked for replacement; create a sibling versioned filename such as `hero-v2.png`.

## When to use
- Generate a new image (concept art, product shot, cover, website hero)
- Generate a new image using one or more reference images for style, composition, or mood
- Edit an existing image (inpainting, lighting or weather transformations, background replacement, object removal, compositing)
- Produce many assets or variants for one task

## When not to use
- Extending or matching an existing SVG/vector icon set, logo system, or illustration library
- Creating simple shapes, diagrams, wireframes, or icons better produced in SVG, HTML/CSS, or canvas
- Making a small project-local asset edit when the source file already exists in an editable native format
- Any task where the user clearly wants deterministic code-native output

## Workflow

1. Decide the intent: `generate` or `edit`.
2. Decide whether the output is preview-only or meant to be consumed by the current project.
3. Collect inputs up front: prompt(s), exact text (verbatim), constraints/avoid list, and any input images.
4. For every input image, label its role explicitly: reference image, edit target, or supporting input.
5. Augment the prompt based on specificity:
   - If the user's prompt is already specific and detailed, normalize it into a clear spec without adding creative requirements.
   - If the user's prompt is generic, add tasteful augmentation only when it materially improves output quality.
6. Call the `ImageGen` tool with a well-structured prompt.
7. Inspect outputs and validate: subject, style, composition, text accuracy, and invariants.
8. Iterate with a single targeted change, then re-check.
9. For project-bound work, move the generated artifact into the workspace and update any consuming code or references.
10. Report the final saved path(s) for any workspace-bound asset(s).

## Prompt augmentation

Reformat user prompts into a structured, production-oriented spec. Make the user's goal clearer and more actionable, but do not blindly add detail.

### Specificity policy

- If the prompt is already specific and detailed, preserve that specificity and only normalize/structure it.
- If the prompt is generic, you may add tasteful augmentation when it will materially improve the result.

Allowed augmentations:
- composition or framing hints
- polish level or intended-use hints
- practical layout guidance
- reasonable scene concreteness that supports the stated request

Not allowed:
- extra characters or objects not implied by the request
- brand names, slogans, palettes, or narrative beats not implied
- arbitrary side-specific placement unless the surrounding layout supports it

## Shared prompt schema

```text
Use case: <taxonomy slug>
Primary request: <user's main prompt>
Scene/backdrop: <environment>
Subject: <main subject>
Style/medium: <photo/illustration/3D/etc>
Composition/framing: <wide/close/top-down; placement>
Lighting/mood: <lighting + mood>
Color palette: <palette notes>
Materials/textures: <surface details>
Text (verbatim): "<exact text>"
Constraints: <must keep/must avoid>
Avoid: <negative constraints>
```

## Use-case taxonomy

Generate:
- photorealistic-natural — candid/editorial lifestyle scenes with real texture and natural lighting.
- product-mockup — product/packaging shots, catalog imagery, merch concepts.
- ui-mockup — app/web interface mockups and wireframes.
- infographic-diagram — diagrams/infographics with structured layout and text.
- scientific-educational — classroom explainers, scientific diagrams, and learning visuals.
- ads-marketing — campaign concepts and ad creatives.
- productivity-visual — slide, chart, workflow, and data-heavy business visuals.
- logo-brand — logo/mark exploration, vector-friendly.
- illustration-story — comics, children's book art, narrative scenes.
- stylized-concept — style-driven concept art, 3D/stylized renders.
- historical-scene — period-accurate/world-knowledge scenes.

Edit:
- text-localization — translate/replace in-image text, preserve layout.
- identity-preserve — try-on, person-in-scene; lock face/body/pose.
- precise-object-edit — remove/replace a specific element.
- lighting-weather — time-of-day/season/atmosphere changes only.
- background-extraction — transparent background / clean cutout.
- style-transfer — apply reference style while changing subject/scene.
- compositing — multi-image insert/merge with matched lighting/perspective.
- sketch-to-render — drawing/line art to photoreal render.

## Transparent images

For transparent-image requests, generate the subject on a perfectly flat solid chroma-key background (`#00ff00` or `#ff00ff` for green subjects), then remove the background locally:

```bash
python "<skill-dir>/scripts/remove_chroma_key.py" \
  --input <source> \
  --out <final.png> \
  --auto-key border \
  --soft-matte \
  --transparent-threshold 12 \
  --opaque-threshold 220 \
  --despill
```

Prompt for transparent requests:
```text
Create the requested subject on a perfectly flat solid #00ff00 chroma-key background for background removal.
The background must be one uniform color with no shadows, gradients, texture, reflections, floor plane, or lighting variation.
Keep the subject fully separated from the background with crisp edges and generous padding.
Do not use #00ff00 anywhere in the subject.
```

## Prompting best practices

- Structure prompt as scene/backdrop → subject → details → constraints.
- Include intended use (ad, UI mock, infographic) to set the mode and polish level.
- Use camera/composition language for photorealism.
- Quote exact text and specify typography + placement.
- For tricky words, spell them letter-by-letter and require verbatim rendering.
- For multi-image inputs, reference images by index and describe how they should be used.
- For edits, repeat invariants every iteration to reduce drift.
- Iterate with single-change follow-ups.

More principles: `references/prompting.md`.
Copy/paste specs: `references/sample-prompts.md`.

## Reference map
- `references/prompting.md`: shared prompting principles.
- `references/sample-prompts.md`: shared copy/paste prompt recipes.
- `scripts/remove_chroma_key.py`: local post-processing helper for transparent-image requests.
