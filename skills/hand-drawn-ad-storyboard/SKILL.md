---
name: hand-drawn-ad-storyboard
description: Create short-video advertising storyboard scripts and storyboard image prompts in a professional hand-drawn director-board style. Use when the user asks for 手绘分镜故事板, 广告分镜, storyboard, shot board, 16:9 storyboard frames, horizontal storyboard sheets, vertical short-video storyboards, or asks to imitate/adapt a finalized ad script into a new storyboard for a brand/product with 8-12 cinematic panels, shot language, action arrows, camera movement, lighting notes, sound cues, and product-selling structure.
---

# Hand Drawn Ad Storyboard

## Goal

Turn a finalized ad script, creative direction, or product brief into a shootable short-video advertising storyboard. Produce a clear 8-12 panel director-style board that can guide filming or AI video generation.

## Intake

Extract or infer:

- Brand / product name
- Duration: 15s, 30s, or 45s
- Core selling point
- Desired mood: premium, healing, energetic, light, tech, luxury, real-life, conversion-focused, or a user-specified tone
- Creative idea or visual hook
- Reference script to imitate, if provided
- Product image or identity notes, if provided

If key details are missing and the user wants a fast draft, make explicit assumptions instead of blocking. Ask only when product category, audience, or claim safety would materially change the storyboard.

## Confirmation Gate

Before any test run, image generation, or full storyboard draft, present a compact confirmation brief and wait for the user to approve or revise it. Do this especially when using inferred information.

The confirmation brief must include:

- Known inputs: list what the user explicitly provided.
- Missing inputs: list what is not provided but would normally improve the output.
- Working assumptions: list the assumptions that will be used if the user approves.
- Proposed creative direction: one or two sentences describing the hook, transformation, and final brand memory.
- Assumed story spine: outline the beat-by-beat narrative structure before drafting, using the user's script as the reference when provided. Include timestamps, beat names, scene intent, and what each beat must prove.
- Proposed output format: duration, panel count, frame ratio, sheet arrangement, and whether an image will be generated.
- Risk notes: mention any product-claim, brand-text, or reference-fidelity risks that matter.

After the brief, ask for approval in one concise line. Do not generate the storyboard table or storyboard image until the user confirms.

## Duration And Panel Count

Choose panel count by duration unless the user specifies it:

- 15s: 8 panels
- 30s: 8-10 panels
- 45s: 10-12 panels

Use a short-video rhythm even when frames are 16:9. Default to a horizontal storyboard sheet unless the user asks for a vertical sheet. For 8 panels, use a 4 x 2 horizontal board; for 10 panels, use a 5 x 2 horizontal board; for 12 panels, use a 4 x 3 or 6 x 2 board depending on legibility. If the user asks for "16:9 竖屏故事板表格", draw each storyboard frame as a cinematic 16:9 panel, then arrange the panels in a vertical storyboard sheet for easy scrolling. If the user explicitly requests a 9:16 canvas, use vertical video frames instead.

## Script Imitation

When the user provides a finalized script and asks for 仿写:

1. Identify the original script's structure: hook, problem, product reveal, demonstration, transformation, scenario expansion, emotional peak, brand lockup.
2. Preserve its pacing logic, persuasion rhythm, shot density, and tone.
3. Rewrite the actual scene content for the new product and selling point.
4. Do not copy long distinctive phrasing unless the user asks to reuse their own words.
5. Keep claims visually demonstrable and avoid unrealistic or medical-style efficacy promises.

If no script is provided, create a clean original version using the structure below.

## Story Structure

Default 30s structure:

1. 0-2s "Golden Hook": first-view pain point, product visual wonder, or result contrast.
2. 2-5s "Problem Expansion": natural human action showing the problem.
3. 5-8s "Product Reveal": first complete product appearance.
4. 8-12s "Key Selling Demonstration": one visible action showing function, texture, effect, or craft.
5. 12-16s "Experience Shift": character state changes from hesitation to confirmation.
6. 16-20s "Usage Expansion": product enters a wider life/work/social scene.
7. 20-25s "Emotional Peak": memorable action with the product at the visual center.
8. 25-30s "Brand Lockup": hero product shot, clean recommendation posture, or product-only ending with logo/subtitle area.

For 15s, compress beats 2/4 and 5/6. For 45s, expand demonstrations, environment transitions, and emotional payoff.

## Required Text Output

Before generating an image, output a storyboard table with one row per panel. Each row must include:

- Panel number and timestamp
- Beat name
- Scene / setting
- Character action
- Product position
- Shot size and lens feel
- Camera angle
- Camera movement
- Lighting direction
- Composition / blank area
- Mood shift
- Sound cue
- Short panel note

Keep language concise and production-ready. The table should read like notes from an advertising director and cinematographer before shooting.

## Drawing Style Rules

If creating or prompting an image, make the storyboard drawing itself:

- Black-and-white only for the actual scene drawing
- Rough pencil linework
- Fast gesture lines
- Minimal shading
- Simple perspective blocks
- Strong readable silhouettes
- Quiet, professional, unfinished preproduction sketch texture

Do not use photorealism, polished comic coloring, decorative illustration, scene clutter, excessive texture, or rendered grayscale painting.

## Annotation Color System

Use color only for annotations, never for the actual scene drawing:

- Red arrows: character action direction
- Blue arrows: camera movement, including push-in, dolly, tracking, pan, or zoom
- Green marks: composition, blank area, subtitle zone, product center point
- Orange marks: lighting direction, including top light, side backlight, soft light, rim light
- Purple marks: emotion, voiceover cue, key ad line
- Black text: short shot labels and panel labels

Keep annotation marks sparse and legible. Do not cover faces, hands, product, or key frame action.

## Annotation Consistency

Avoid contradictions between the drawn panel, per-panel notes, and the shared legend.

- Prefer the horizontal board format: each panel has a drawing area on top and a short note strip underneath. Do not use a right-side note column unless the user asks for it.
- Use one shared color legend in the bottom footer of the whole sheet: red = character/action movement; blue = camera movement; green = composition/product center/blank area; orange = lighting direction; purple = emotion/voiceover/key phrase.
- Put sparse colored arrows/marks directly inside the panel drawing area. The bottom footer explains the color system once.
- Per-panel note strips should use concise text: shot size, camera angle/move, action, product position, lighting, sound or mood cue.
- Do not repeat a full color legend in every panel. If a per-panel note uses a colored cue, it must correspond to a visible mark in that panel.
- The footer may contain only plain text and the color legend. Do not generate logos, icons, mascots, badges, seals, brand marks, watermark graphics, decorative symbols, or invented sponsor marks unless the user explicitly provides and requests them.
- Keep full explanations in the separate storyboard table; keep in-image notes short enough to read.

## Image Prompt Template

When the user wants the board drawn, compose one image-generation prompt:

```text
Create one professional advertising director hand-drawn storyboard sheet for a short-video ad, arranged as [panel count] cinematic 16:9 panels in a horizontal storyboard table, usually [grid arrangement] for the selected panel count. Each panel has a drawing area on top and a short note strip underneath. Add one clean footer across the bottom with plain text only: the brand/product title, duration/panel count, and a shared color legend. Do not generate any logos, icons, badges, seals, watermark graphics, decorative symbols, or invented sponsor marks in the footer. The actual storyboard drawings are black-and-white only: rough pencil lines, fast gesture lines, minimal shading, simple perspective structure, strong readable silhouettes, quiet unfinished preproduction sketch texture.

Product / brand: [brand and product].
Duration: [duration].
Mood: [mood].
Core selling point: [selling point].
Creative idea: [creative idea].

Panel content:
[one concise numbered line per panel, with action, product position, shot size, camera angle, camera movement, lighting, composition, mood, and sound cue.]

Annotation system: red arrows for character action; blue arrows for camera movement; green marks for composition, blank area, subtitle zone, and product center; orange marks for lighting direction; purple marks for emotion, voiceover, and key ad line; black text for panel labels and brief shot notes. Use sparse colored annotation marks only inside the drawings. Explain the color system once in the bottom footer legend instead of repeating it in every panel.

The result should look like a professional ad director and cinematographer's pre-shoot storyboard, clear short-video rhythm presented on a horizontal pitch-board sheet, premium cinematic camera language, natural performance, product selling point obvious, suitable for filming or AI video generation. No polished color illustration, no photorealistic render, no clutter, no decorative background, no extra branding beyond product/board labels.
```

If a product reference image is supplied, include it as visual identity reference and ask to preserve the product silhouette, proportions, materials, label placement, and distinctive details.

## Quality Checklist

Verify before final response:

- The output uses 8-12 panels unless the user requested otherwise.
- Every panel has action, product position, shot language, motion, lighting, composition, mood, and sound.
- The story has a clear hook, product reveal, selling demonstration, transformation, peak, and brand lockup.
- Claims are visual and plausible.
- The storyboard is useful for shooting or AI video generation.
- If an image was generated, the scene drawings remain black-and-white and colored marks appear only as annotations.
