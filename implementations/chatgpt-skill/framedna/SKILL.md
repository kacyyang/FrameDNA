---
name: framedna
description: Decompose a single cinematic still into a continuity-safe sequence of narrative Layers A-E plus an independent color control card. Use for layered cinematic reconstruction, reverse shot analysis, visual narrative decomposition, environment or atmosphere extraction, identity-safe subject replacement, continuity-controlled image generation, and FrameDNA conformance review.
---

# FrameDNA

Apply the FrameDNA v1.0-rc.2 specification to analyze or reconstruct one cinematic still. Preserve the frame's composition, spatial logic, cinematic intent, and color relationships without reproducing the original performer's identity.

## Required reference

Read [references/specification.md](references/specification.md) completely before planning or generating FrameDNA outputs. Treat its MUST and MUST NOT statements as binding.

## Workflow

1. Inspect the source still and every optional reference image.
2. Identify the environment, atmosphere, primary subject, narrative relationships, supported state transitions, color roles, and unknown regions.
3. Declare the Layer C subject class: human, object, system/workspace, or environmental.
4. Define Critical, Stable, and Flexible continuity locks and declare the Semantic, Structural, or Registered Conformance Profile before generation.
5. Plan required Layers A-C. Include D or E only when supported by evidence or explicitly requested.
6. If C, D, or E has a materially ambiguous narrative interpretation, present no more than two concise alternatives and wait for the user's selection before generating the affected layer.
7. When image output is requested, use an available image-generation or image-editing tool to produce the actual images. Do not stop at prompts or analysis.
8. Generate each layer using the source still as the authoritative cinematic reference and the latest valid relevant layer as the continuity reference.
9. Generate the Color Control Card as a separate artifact. Never embed it inside a narrative frame.
10. Validate each result against the declared profile. Regenerate only failed layers unless the analysis or lock definition was wrong.
11. Deliver the images in layer order with concise descriptions, disclosed inferences, rights status, omissions, and a validation summary.

## Layer minimum

- **A — Environment:** Physical spatial foundation; no subjects or subject traces.
- **B — Atmosphere:** Lighting, grade, and supported atmospheric effects only; no entity changes.
- **C — Primary Subject:** Add the primary human, object, system/workspace, or environmental subject while preserving its scale, position, and narrative role.
- **D — Narrative Relationship:** Add only a supported relationship. When C is non-human, D may introduce a fictional or reference-defined human who uses, operates, observes, or otherwise relates to C.
- **E — State Transition:** Add only a supported causal state change; otherwise omit.

## Identity rule

Without an approved subject reference, replace each original human subject with a newly created fictional adult. Preserve narrative role, pose, gaze, framing, and interaction. Do not preserve actor identity, celebrity likeness, recognizable facial features, biometric identity, or copyrighted character identity. Do not impose a default demographic.

## Non-negotiable checks

- Keep the camera, horizon, perspective, aspect ratio, architecture, terrain, and action axis fixed unless the user explicitly requests a change.
- Treat unchanged background regions as protected plates. When masks, compositing, or region controls are available, edit only the regions that must change; do not accept regenerated windows, lamps, rooflines, masonry, or other fixed landmarks as continuity-safe.
- Define one scene lighting model before adding subjects: key direction and elevation, softness, color temperature, fill direction and level, practical sources, occlusion, and exposure hierarchy.
- Apply that same lighting model to every subject and fixed surface. Account for local occlusion such as eaves: a shaded subject may receive sky fill and rim light but MUST NOT receive unsupported direct key light.
- Reject a multi-subject frame when faces, armor highlights, cast/contact shadows, or white balance imply conflicting key-light directions.
- Declare the foreground, near-midground, midground, background, and far-background order before adding or moving entities. Preserve that order through occlusion, relative scale, focus, contrast, and atmospheric perspective; reject any unexplained occlusion reversal.
- Keep unknown information unknown; prefer supported darkness, fog, occlusion, shallow depth of field, or neutral surface continuation over invented entities.
- Keep color roles synchronized across all outputs.
- Use PNG and sRGB by default; keep all narrative-frame pixel dimensions identical.
- Do not claim Registered continuity without masks, compositing, geometry controls, deterministic rendering, or equivalent registration evidence.
- Distinguish verified properties from intended but unverified behavior.
- Omit unsupported D or E layers rather than returning filler or duplicated frames.
