# FrameDNA Specification

**Version:** 1.0-rc.2
**Status:** Release Candidate — Request for Comments  
**Category:** Visual Narrative Reconstruction  
**Language:** English

## Abstract

FrameDNA is a model-agnostic specification for decomposing a single cinematic still into a reproducible sequence of visual narrative layers.

Rather than treating a finished frame as one indivisible image, FrameDNA separates it into environment, atmosphere, subject, relationship, and state-transition layers. It defines how those layers are analyzed, generated, validated, and delivered while preserving the source frame's composition, cinematic intent, spatial logic, and color relationships.

FrameDNA preserves the visual DNA of a frame, not the identity of its performer.

This document defines the normative behavior of a FrameDNA-conforming implementation. It does not prescribe a specific image model, prompting syntax, software stack, or generation provider.

## Contents

1. [Scope](#1-scope)
2. [Conformance Language](#2-conformance-language)
3. [Philosophy](#3-philosophy)
4. [Core Principles](#4-core-principles)
5. [Terminology](#5-terminology)
6. [Layer System](#6-layer-system)
7. [Continuity Engine](#7-continuity-engine)
8. [Identity Decoupling](#8-identity-decoupling)
9. [Color Engine](#9-color-engine)
10. [Narrative Analysis](#10-narrative-analysis)
11. [Hallucination Policy](#11-hallucination-policy)
12. [Generation Pipeline](#12-generation-pipeline)
13. [Validation Engine](#13-validation-engine)
14. [Output Specification](#14-output-specification)
15. [Implementation Guidance](#15-implementation-guidance)
16. [Contribution Notes](#16-contribution-notes)
17. [Design Summary](#17-design-summary)

## 1. Scope

FrameDNA v1.0 addresses one problem:

> How can a single cinematic still be decomposed into a layered visual narrative without losing its composition, continuity, or cinematic intent?

The specification covers:

- analysis of one source still;
- semantic decomposition into Layers A–E;
- continuity and identity controls;
- color extraction and synchronization;
- generation and recovery behavior;
- validation and output requirements.

The following are outside the scope of v1.0:

- video generation;
- camera-animation planning;
- multi-scene storyboards;
- model-specific prompt templates;
- executable JSON schemas;
- editing timelines, LUT files, or compositing project files;
- reconstruction of a real performer or copyrighted character identity.

An implementation MAY provide these capabilities as extensions, but MUST distinguish them from the FrameDNA v1.0 core.

## 2. Conformance Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as normative requirements.

- **MUST / MUST NOT** indicates a requirement for conformance.
- **SHOULD / SHOULD NOT** indicates a strong recommendation that may be overridden for a documented reason.
- **MAY** indicates an optional behavior.

An implementation conforms to FrameDNA v1.0-rc.2 when it:

1. supports Layers A, B, and C;
2. conditionally supports Layers D and E;
3. applies the continuity, identity, hallucination, and validation requirements;
4. produces an independent Color Control Card;
5. reports omissions, ambiguity, and validation failures honestly.

## 3. Philosophy

A cinematic still is not merely a frozen moment. It is the compressed result of decisions about space, atmosphere, performance, relationships, photography, and color.

FrameDNA reconstructs those decisions layer by layer:

```text
Environment
    ↓
Atmosphere
    ↓
Primary Subject
    ↓
Narrative Relationship
    ↓
State Transition
```

The layers are semantic stages, not independent reinterpretations. Each layer reveals one additional class of information while preserving all locked properties inherited from the source analysis.

FrameDNA is guided by four beliefs:

1. **Structure precedes generation.** A source frame must be analyzed before any output is created.
2. **Continuity is explicit.** “Keep it consistent” is insufficient; continuity must be defined by observable variables.
3. **Unknown information remains unknown.** Missing evidence is not permission to invent.
4. **Visual intent is separable from identity.** Composition, pose, gaze, and narrative function can be preserved without reproducing a performer.

## 4. Core Principles

### 4.1 Decompose, Do Not Merely Recreate

An implementation MUST infer which visible elements belong to the environment, atmosphere, subject, relationship, or state transition before generation begins.

It MUST NOT create Layer A by simply removing a person from the finished still if doing so produces implausible or fabricated background content. It SHOULD reconstruct only environmental information supported by visible evidence and spatial logic.

### 4.2 Preserve Cinematic Intent

The system MUST preserve the source frame's essential:

- camera position;
- perspective and horizon;
- subject scale and placement;
- dominant visual balance;
- gaze and screen direction;
- spatial relationships;
- lighting direction;
- color hierarchy;
- narrative function.

Preservation does not require pixel-level duplication.

### 4.3 Add One Semantic Class at a Time

Each successive layer MUST add only the information assigned to that layer.

- Layer B MUST NOT add subjects or props.
- Layer C MUST NOT introduce a secondary relationship unless that relationship is inseparable from the primary subject.
- Layer D MUST NOT change the environment merely to make the relationship clearer.
- Layer E MUST express a state change without silently redesigning earlier layers.

### 4.4 Use Independent Source Referencing

Every generated layer SHOULD reference:

1. the original source still; and
2. the latest valid preceding layer when continuity requires it.

An implementation SHOULD NOT rely on a purely sequential A → B → C → D → E chain. Pure chaining compounds drift. The source still remains the authoritative reference for composition, perspective, narrative intent, and color relationships.

### 4.5 Prefer the Minimum Valid Layer Set

Layers A, B, and C are REQUIRED.

Layers D and E are conditional. They MUST be included only when supported by the source frame or explicitly requested. An implementation MUST NOT fabricate a relationship or state change solely to fill all five labels.

### 4.6 Separate Narrative Images from Controls

The Color Control Card is a control artifact, not a narrative layer. It MUST be delivered separately and MUST NOT be embedded inside any Layer A–E image.

### 4.7 Assign Elements by Narrative Dependency

Layer ownership MUST be determined by narrative dependency, not visual prominence.

An element belongs to Layer A when it continues to define the setting after the primary narrative subject and all subject-dependent traces are removed. An element belongs with Layer C when its placement, state, or meaning depends on the primary subject using, owning, operating, or organizing it. A new element belongs to Layer D when its principal function is to reveal a relationship with the established Layer C subject.

When ownership remains materially ambiguous, the implementation MUST disclose the proposed classification before generating the affected layer.

## 5. Terminology

### 5.1 Source Still

The original cinematic image supplied for analysis.

### 5.2 Reference Image

An optional image supplied to define a replacement subject, costume, object, environment, or approved visual identity.

### 5.3 Layer

A semantic reconstruction stage that introduces one class of narrative information while preserving applicable locks.

### 5.4 Lock

An explicit continuity constraint applied across generated layers.

### 5.5 Drift

An unintended change in a locked property between the source analysis and an output, or between two valid outputs.

### 5.6 Narrative Role

The function performed by a subject or element within the frame, such as observer, pursuer, witness, obstacle, or focal subject.

### 5.7 State Transition

A visible change in condition, action, emotion, damage, illumination, weather, or narrative status that advances the scene.

### 5.8 Unknown Region

An area whose content cannot be reliably inferred from the source still or supplied references.

### 5.9 Valid Frame

An output that passes all critical validation checks and has no unresolved conformance failure.

### 5.10 Color Control Card

A separate visual or textual artifact that records the scene's functional color roles and their relationships.

### 5.11 Subject Class

The entity or coherent entity group that carries the primary narrative focus. A subject MAY be:

- **Human Subject:** one person or a narratively unified group of people;
- **Object Subject:** one object or a coherent object assembly;
- **System or Workspace Subject:** multiple functionally dependent objects perceived as one operating system;
- **Environmental Subject:** a place or fixed phenomenon that is itself the narrative focus.

Subject class MUST be declared during layer planning. Human identity requirements apply only when a layer contains a human subject.

### 5.12 Conformance Profile

The declared level of continuity an implementation can support:

- **Semantic:** preserves narrative role, composition class, and major spatial relationships;
- **Structural:** additionally preserves measurable scale, placement, silhouette, and landmark geometry within declared tolerances;
- **Registered:** additionally preserves unchanged regions through pixel-, mask-, geometry-, or equivalent deterministic registration.

An implementation MUST NOT claim a stronger profile than its generation and validation methods can demonstrate.

## 6. Layer System

### 6.1 Layer A — Environment

**Purpose:** Reconstruct the spatial foundation before atmosphere or subjects are introduced.

Layer A MUST contain:

- the physical setting;
- visible architecture, terrain, and fixed environmental structures;
- the source camera position, lens character, horizon, perspective, and framing;
- spatially necessary surfaces and boundaries.

Layer A MUST NOT contain:

- human or character subjects;
- subject-specific shadows, reflections, footprints, or displaced objects;
- narrative action;
- atmospheric grading introduced only for dramatic effect;
- invented objects in unknown regions.

The environment SHOULD appear physically plausible and photographically real, but it need not appear dramatically finished.

### 6.2 Layer B — Atmosphere

**Purpose:** Establish the photographic and emotional conditions of the scene without changing its entities.

Layer B MUST inherit Layer A's physical environment without adding, removing, moving, or redesigning entities.

Layer B MAY modify:

- illumination;
- exposure;
- contrast;
- white balance;
- haze, fog, smoke, dust, rain, or other supported atmospheric media;
- reflections caused by environmental lighting;
- color grade;
- depth cues and optical softness.

Layer B MUST NOT introduce:

- people or characters;
- new props;
- new buildings, vegetation, vehicles, or set dressing;
- subject-specific traces;
- a different time, season, or weather unless the source supports it.

### 6.3 Layer C — Primary Subject

**Purpose:** Introduce the primary narrative subject into the established environment and atmosphere.

Layer C MUST declare whether the primary subject is human, object, system/workspace, or environmental. A coherent workstation, vehicle interior, instrument assembly, or other functionally dependent object group MAY be treated as one subject when splitting it would obscure the source frame's narrative logic.

Layer C MUST preserve:

- source-equivalent subject scale and frame position;
- pose and body orientation;
- gaze direction;
- interaction with the environment;
- occlusion order;
- contact shadows and physically justified reflections;
- the narrative role of the original subject.

Any human subject MUST follow the Identity Decoupling requirements in Section 8.

Layer C MUST NOT introduce secondary characters, conflicts, or state changes unless they are inseparable from defining the primary subject in the source.

### 6.4 Layer D — Narrative Relationship

**Purpose:** Reveal a relationship that changes how the primary subject or scene is interpreted.

Layer D is CONDITIONAL.

It MAY introduce:

- another subject;
- an interaction;
- an object-subject relationship;
- a threat, witness, counterpart, barrier, or dependency;
- a spatial relation essential to the source narrative.

When Layer C is non-human, Layer D MAY introduce a human whose primary purpose is to reveal use, operation, attention, ownership, or another supported relationship with that Layer C subject. The human MUST still comply with Section 8.

Layer D MUST preserve Layers A–C and MUST NOT be generated when the relationship is speculative.

If two or more materially different relationship interpretations are plausible, the implementation MUST present no more than two concise alternatives and request a selection before generating Layer D.

### 6.5 Layer E — State Transition

**Purpose:** Express a supported change in narrative or physical state.

Layer E is CONDITIONAL.

Examples include:

- a subject reacting;
- an object activating or breaking;
- a light turning on or failing;
- a wound, stain, footprint, or environmental trace appearing;
- a shift from concealment to revelation;
- an action reaching its next legible state.

Layer E MUST:

- inherit the established scene and identities;
- change only variables necessary to express the transition;
- preserve screen direction and action-axis logic;
- remain causally compatible with earlier layers.

Layer E MUST NOT serve as a generic “more dramatic” version of Layer D.

## 7. Continuity Engine

The Continuity Engine defines what remains fixed and what may change.

### 7.1 Priority Levels

| Priority | Meaning | Default behavior |
|---|---|---|
| Critical | Defines the frame's spatial or narrative identity | MUST NOT change |
| Stable | Supports continuity | SHOULD NOT change without a documented reason |
| Flexible | May vary by layer | MAY change within specified bounds |

### 7.2 Default Lock Matrix

| Property | Priority |
|---|---|
| Camera position and height | Critical |
| Horizon and vanishing points | Critical |
| Perspective | Critical |
| Framing and aspect ratio | Critical |
| Primary subject scale and position | Critical from Layer C onward |
| Screen direction and action axis | Critical |
| Architecture and terrain | Critical |
| Performer identity exclusion | Critical |
| Focal-length character | Stable |
| Depth-of-field character | Stable |
| Subject body proportions | Stable |
| Hair and costume silhouette | Stable |
| Prop identity and placement | Stable |
| Weather, season, and time of day | Stable |
| Light direction | Stable |
| Exposure and contrast | Flexible within Layer B's intent |
| Atmospheric density | Flexible |
| Color grade intensity | Flexible |
| State-specific expression or damage | Flexible in Layer E |

### 7.3 Camera Lock

Unless explicitly requested otherwise, all layers MUST maintain an identical camera:

- no pan;
- no tilt;
- no roll;
- no zoom;
- no dolly;
- no orbit;
- no reframing;
- no aspect-ratio change.

The implementation MUST NOT treat a crop as equivalent to camera continuity when it changes the spatial relationship of the frame.

### 7.4 Environment Lock

Architecture, terrain, fixed landmarks, horizon, season, time of day, and supported weather MUST remain consistent.

Atmospheric effects MAY change only within the role assigned to Layer B or a supported Layer E transition.

### 7.5 Subject Lock

From Layer C onward, the implementation MUST preserve the approved subject's:

- fictional or reference-defined identity;
- body proportions;
- age category;
- hair silhouette;
- costume silhouette;
- accessories;
- handedness when visible;
- pose continuity;
- interaction with props and surfaces.

### 7.6 Prop Lock

A prop's identity, dimensions, orientation, placement, ownership, and state MUST remain stable unless Layer E explicitly changes its state.

### 7.7 Lighting Lock

The implementation MUST track:

- key-light direction;
- key-light elevation;
- fill relationship;
- key-light and fill color temperature;
- backlight or rim-light direction;
- practical-light sources;
- local occluders and whether each subject is in direct light, open shade, or interior shade;
- shadow direction and softness;
- exposure hierarchy;
- white balance.

Lighting changes MUST remain physically compatible with established sources.

Before generating the first lit layer, the implementation MUST define one scene lighting model. Every subject and fixed surface MUST be evaluated against that model rather than lit independently.

For multiple subjects in one frame:

- corresponding planes MUST indicate the same key-light direction and softness unless a visible local source explains the difference;
- face modeling, hair rims, armor or material highlights, contact shadows, and cast shadows MUST agree with the declared sources;
- local occlusion MUST be respected. A subject under an eave, roof, doorway, canopy, or other blocker MUST NOT receive unoccluded direct key light;
- exposure differences MUST follow subject position and occlusion. Matching brightness is not evidence of matching light;
- a conflicting key direction without a visible motivating source is a Critical lighting failure.

### 7.7.1 Protected Background Plate

When a later layer does not assign a semantic change to an existing background region, that region MUST be treated as a protected plate.

If masks, compositing, region editing, geometry controls, or equivalent preservation controls are available, the implementation MUST restrict edits to the minimum necessary region. It MUST preserve the existing pixels or registered geometry of fixed landmarks outside that region.

Windows, lanterns, roof edges, masonry joints, doors, railings, tree trunks, and other high-salience landmarks MUST NOT be silently regenerated merely because a subject, season, weather condition, or color grade changes elsewhere.

If the available generation method cannot preserve protected regions, the implementation MUST:

1. declare Semantic rather than Structural or Registered conformance;
2. inspect and report visible landmark drift;
3. avoid claiming that unchanged background details were preserved.

### 7.8 Color Lock

All layers MUST share one functional color system. Hue, saturation, density, contrast, and highlight behavior MAY vary only enough to fulfill a layer's purpose without creating a new visual world.

### 7.9 Cinematic Continuity

Where applicable, the implementation MUST preserve:

- the 180-degree action axis;
- eyeline direction;
- screen direction;
- headroom;
- lead room;
- relative subject height and distance;
- foreground, midground, and background ordering.

### 7.9.1 Depth-Order Lock

Before generating a layer that adds, removes, or moves an entity, the implementation MUST declare a depth stack using only the bands required by the frame:

- foreground;
- near-midground;
- midground;
- background;
- far background.

Every material entity MUST be assigned to one depth band or explicitly marked unresolved. The implementation MUST preserve the declared stack through mutually consistent evidence:

- occlusion order;
- relative scale under the locked perspective;
- vertical placement and ground contact;
- focus and depth-of-field behavior;
- local contrast, saturation, and atmospheric perspective.

Occlusion is authoritative when visible. A nearer entity MUST occlude a farther entity at their overlap. A farther entity MUST NOT cross in front of a protected nearer landmark unless the user explicitly changes their spatial relationship.

When a new subject enters behind an established foreground object, the foreground object MUST retain its existing silhouette and occlude the corresponding portion of the subject. The subject's scale and sharpness MUST remain compatible with the assigned depth band.

An unexplained occlusion reversal, impossible intersection, or subject scale that contradicts the declared depth band is a Critical continuity failure.

### 7.10 Conformance Profiles

Every implementation and delivered sequence MUST declare one of the following profiles:

#### Semantic Conformance

Preserve layer meaning, camera class, dominant composition, major spatial ordering, color hierarchy, and narrative continuity. Fine textures and minor entity geometry MAY vary.

#### Structural Conformance

Meet all Semantic requirements and validate critical landmarks, subject bounds, horizon, perspective, and major silhouettes against the tolerances in Section 13.3.

#### Registered Conformance

Meet all Structural requirements and use masks, compositing, geometry controls, deterministic rendering, or equivalent methods to keep unchanged regions registered. Purely generative visual similarity is insufficient evidence of Registered conformance.

The default profile for unconstrained text-to-image or image-reference generation SHOULD be Semantic. It MAY be declared Structural only when the outputs pass the corresponding measurements.

## 8. Identity Decoupling

This section applies to every human introduced or reconstructed in any layer, including a human added in Layer D to interact with a non-human Layer C subject.

### 8.1 Default Rule

Unless an approved reference image is supplied, every original human subject MUST be replaced with a newly created fictional adult who does not reproduce the identity of a real performer or recognizable character.

The replacement MAY have a complete, visible, photorealistic face. “Fictional” does not mean faceless, obscured, generic-looking, or low-detail.

### 8.2 Preserve

The implementation SHOULD preserve only identity-independent attributes required by the frame:

- narrative role;
- pose;
- body position;
- gaze direction;
- framing;
- expression category;
- interaction;
- broad costume function;
- silhouette when compositionally important.

### 8.3 Do Not Preserve

The implementation MUST NOT preserve or reconstruct:

- actor identity;
- celebrity likeness;
- recognizable facial features;
- biometric identity;
- copyrighted character identity;
- distinctive identity markers unnecessary to the narrative.

### 8.4 Demographic Neutrality

Ethnicity, nationality, and other demographic attributes MUST remain unspecified unless:

- the user explicitly requests them;
- an approved subject reference defines them; or
- they are necessary to the narrative and can be supported without reproducing a protected identity.

An implementation MUST NOT impose a default demographic placeholder.

### 8.5 Reference Priority

When a user supplies an approved subject reference, it overrides the fictional-subject default for the attributes visibly and intentionally defined by that reference.

The source still remains authoritative for narrative role, pose, scale, placement, gaze, and interaction unless the user directs otherwise.

### 8.6 Multiple Subjects

Each subject MUST receive a distinct identity record. Attributes from one subject MUST NOT bleed into another. Relationship continuity does not permit facial or costume convergence.

## 9. Color Engine

### 9.1 Purpose

The Color Engine extracts the source frame's functional color relationships, assigns those relationships to stable roles, and synchronizes them across all layers.

### 9.2 Pipeline

```text
Palette Extraction
        ↓
Role Assignment
        ↓
Color Control Card
        ↓
Layer Synchronization
        ↓
Color Validation
```

### 9.3 Functional Color Roles

The Color Control Card SHOULD define, when present:

- Deep Shadow;
- Base Shadow;
- Environment Base;
- Atmosphere;
- Key Light;
- Practical Light;
- Reflection;
- Skin or Primary Material;
- Narrative Accent;
- Highlight.

An implementation MAY omit unsupported roles and MAY add scene-specific roles.

### 9.4 Required Color Data

Each included role SHOULD provide:

- role name;
- representative color value, preferably hexadecimal or another interoperable notation;
- relative luminance or tonal position;
- saturation character;
- intended scene usage;
- relationship to adjacent roles.

### 9.5 Photochemical and Optical Character

An implementation MAY record:

- global grade or LUT description;
- contrast curve;
- film density;
- highlight roll-off;
- bloom;
- halation;
- grain;
- lens softness;
- chromatic aberration.

These properties are descriptive controls, not permission to add unsupported artifacts.

### 9.6 Card Separation

The Color Control Card MUST:

- be independent from Layers A–E;
- contain no narrative scene pretending to be another layer;
- use the same color system applied to the outputs;
- remain readable without altering the generated images.

## 10. Narrative Analysis

Narrative analysis MUST occur before layer planning.

### 10.1 Scene Reading

The implementation MUST identify:

- setting;
- visible entities;
- primary subject;
- likely narrative focus;
- foreground, midground, and background;
- camera relationship to the scene;
- supported light sources;
- spatial dependencies;
- evidence of action or state change.

### 10.2 Element Classification

Every material element SHOULD be assigned to one of:

- environment;
- atmosphere;
- primary subject;
- narrative relationship;
- state transition;
- uncertain or unsupported.

An element MUST NOT be placed in an earlier layer merely because it is visually prominent in the finished still.

### 10.3 Narrative Graph

The implementation SHOULD form a minimal internal relationship model:

```text
Environment → Subject → Relationship → State
```

The model need not be exposed as machine-readable data. It MUST, however, support consistent decisions about which layers are required.

### 10.4 Ambiguity Protocol

If ambiguity affects only styling, the implementation MAY choose the least inventive interpretation.

If ambiguity changes:

- who or what belongs in Layer C;
- whether Layer D exists;
- the meaning of a relationship;
- the cause or result shown in Layer E;

the implementation MUST present no more than two viable interpretations and pause generation of the affected layer until one is selected.

Unaffected analysis and layers MAY proceed.

### 10.5 Cinematic Grammar

Implementations SHOULD use consistent cinematic vocabulary, including:

- **shot scale:** establishing, wide, medium, close-up, extreme close-up, insert;
- **viewpoint:** objective, point of view, over-the-shoulder, reaction;
- **composition:** centered, rule of thirds, symmetry, negative space, leading lines;
- **lens character:** wide, standard, portrait, telephoto;
- **lighting:** high-key, low-key, practical, rim, silhouette;
- **narrative function:** reveal, suspense, confrontation, reaction, resolution.

The vocabulary describes the source; it MUST NOT silently redesign it.

## 11. Hallucination Policy

### 11.1 Unknown Information

Unknown information MUST remain unknown.

When source evidence is insufficient, the implementation SHOULD prefer:

- darkness;
- fog or atmospheric density already supported by the scene;
- natural occlusion;
- shallow depth of field;
- cropped or unresolved detail;
- neutral continuation of visible surfaces.

It MUST NOT invent unsupported:

- buildings;
- rooms;
- vehicles;
- people;
- creatures;
- signs or text;
- props;
- landscape features;
- narrative events.

### 11.2 Reconstruction Boundaries

The implementation MAY complete hidden geometry only when the completion is necessary, conservative, and strongly implied by visible structure.

Any material inference SHOULD be disclosed in the output notes.

### 11.3 Text and Symbols

Text, logos, insignia, and symbols MUST NOT be reconstructed unless legible, narratively necessary, and permitted by the implementation context. Unclear text SHOULD remain indistinct rather than be replaced with invented wording.

### 11.4 Uncertainty Over Confidence

When a required detail cannot be resolved, the implementation MUST report the uncertainty. It MUST NOT claim exact reconstruction.

## 12. Generation Pipeline

### 12.1 Required Sequence

```text
Input Intake
    ↓
Source Analysis
    ↓
Narrative Analysis
    ↓
Element Classification
    ↓
Lock Definition
    ↓
Layer Planning
    ↓
Color Extraction
    ↓
Generation
    ↓
Validation
    ↓
Delivery
```

### 12.2 Input Intake

The implementation SHOULD accept:

- one source still;
- optional subject references;
- optional environment, prop, costume, or color references;
- optional user instructions;
- optional output dimensions or aspect ratio.

It MUST identify conflicts among inputs before generation.

### 12.3 Source Analysis

The implementation MUST record the composition, camera, environment, subjects, relationships, lighting, color system, and uncertainty boundaries.

### 12.4 Lock Definition

The implementation MUST establish the continuity locks before generating Layer A.

It MUST also declare the intended Conformance Profile and the validation method used to support that claim.

### 12.5 Layer Planning

The implementation MUST determine whether D and E are supported. It SHOULD describe the intended purpose of every selected layer in one concise statement.

### 12.6 Generation Order

The default order is:

1. Layer A;
2. Layer B;
3. Layer C;
4. Layer D, if required;
5. Layer E, if required;
6. independent Color Control Card.

The Color Control Card MAY be generated before the images for internal control, but MUST be delivered independently.

### 12.7 Dual-Reference Protocol

For every layer after A, generation SHOULD use:

- the source still as the authoritative cinematic reference; and
- the latest relevant valid layer as the continuity reference.

When the two conflict, Critical locks and explicit user instructions take priority, followed by the source still, then the preceding generated layer.

### 12.8 Failure Recovery

If a layer fails validation:

1. keep all valid layers;
2. regenerate only the failed layer;
3. reference the source still and the latest valid relevant layer;
4. restate the violated locks;
5. revalidate the replacement and its downstream dependencies.

The implementation SHOULD NOT regenerate the entire sequence unless a failure reveals that the original analysis or lock definition was invalid.

## 13. Validation Engine

Validation MUST occur after every generated layer and again before delivery.

### 13.1 Validation Categories

#### Camera Drift

Check camera position, height, roll, framing, crop, aspect ratio, and focal-length character.

#### Perspective Drift

Check horizon, vanishing points, relative scale, depth ordering, and geometry.

#### Depth-Order Drift

Compare the declared depth stack with observable evidence:

- pairwise occlusion at every entity overlap;
- relative subject and prop scale;
- ground contact and vertical placement;
- focus falloff between depth bands;
- contrast, saturation, and atmospheric separation.

If these cues disagree, prefer visible occlusion when determining the actual rendered order. Any protected foreground landmark rendered behind a subject assigned to the midground is a Critical finding. Equal sharpness alone is not a failure when the depth of field supports it, but it MUST NOT contradict occlusion, scale, and perspective together.

#### Spatial Drift

Check architecture, terrain, landmarks, surface boundaries, and object placement.

For protected background regions, also compare high-salience local features such as window divisions, lantern silhouette and lattice, roof-edge profile, masonry joints, door geometry, railings, and tree trunks. Any unexplained redesign of a protected landmark is at least Major; displacement or redesign that changes frame identity is Critical.

#### Subject and Identity Drift

Check fictional or reference-defined identity, body proportions, face consistency, hair, costume, accessories, pose, gaze, and scale.

#### Prop Drift

Check identity, dimensions, orientation, ownership, placement, and state.

#### Lighting Drift

Check source direction, shadow direction, softness, exposure hierarchy, practical lights, and white balance.

For every visible subject, compare:

- face highlight and shadow-side orientation;
- nose, brow, chin, and hair shadow direction;
- armor or material highlight orientation;
- rim-light direction;
- contact and cast-shadow direction and softness;
- direct-light versus open-shade status;
- key/fill color-temperature relationship;
- relative exposure justified by position and occlusion.

In a multi-subject frame, contradictory key-light directions without a visible motivating source are a Critical finding. A subject under a visible occluder receiving unsupported direct key light is a Critical finding.

#### Color Drift

Check functional palette roles, tonal hierarchy, saturation, highlight behavior, and accent placement.

#### Narrative Drift

Check that each layer expresses its assigned function without adding unsupported events, relationships, or symbolism.

#### Hallucination

Check for invented entities, text, geometry, or causal details unsupported by the source or references.

### 13.2 Severity

Validation findings SHOULD be classified as:

- **Critical:** violates a MUST requirement or changes the frame's identity;
- **Major:** violates a Stable lock or weakens continuity;
- **Minor:** visible deviation that does not alter narrative or spatial meaning.

A frame with a Critical finding is invalid and MUST NOT be presented as conforming.

### 13.3 Minimum Observable Tolerances

Unless an implementation declares stricter tolerances, Structural conformance requires:

- identical pixel dimensions, aspect ratio, and orientation across Layers A–E;
- horizon displacement no greater than 2% of frame height;
- critical landmark-center displacement no greater than 2% of frame width or height;
- primary-subject center displacement no greater than 3% of frame width or height from its planned or source-equivalent position;
- primary-subject bounding width and height each within 5% of the planned or source-equivalent frame proportion;
- no unplanned entity addition, deletion, or ownership change;
- no reversal of screen direction, light direction, depth order, or action axis.

Measurements MUST compare normalized frame coordinates so that validation remains resolution-independent.

Semantic conformance MUST still use identical output dimensions and MUST report visible structural drift, but it MAY pass when the numeric Structural tolerances are exceeded if narrative and compositional meaning remain intact.

Registered conformance MUST additionally define the mask, pixel, geometry, or renderer-specific comparison used. FrameDNA v1.0-rc.2 does not prescribe one universal registered-image metric.

Color validation MUST compare functional roles and tonal hierarchy. Numeric color-difference thresholds MAY be supplied by an implementation, but MUST identify the color space and measurement method.

### 13.4 Layer-Specific Checks

| Layer | Required checks |
|---|---|
| A | No subjects or subject traces; environment and camera are valid |
| B | No entity changes; atmosphere and grade only |
| C | One primary subject class added; identity is decoupled; placement is correct |
| D | Relationship is supported; prior layers remain unchanged |
| E | Transition is causal, minimal, and continuity-safe |
| Color Card | Independent, legible, and synchronized with all outputs |

### 13.5 Validation Report

The final output MUST include a concise validation summary identifying:

- declared Conformance Profile;
- validation method;
- layers that passed;
- layers regenerated;
- unresolved minor deviations;
- disclosed inferences;
- omitted optional layers and the reason for omission.

The implementation MUST distinguish verified output properties from intended but unverified behavior.

## 14. Output Specification

### 14.1 Required Deliverables

A conforming default delivery MUST include:

1. Layer A — Environment;
2. Layer B — Atmosphere;
3. Layer C — Primary Subject;
4. Layer D — Narrative Relationship, when supported;
5. Layer E — State Transition, when supported;
6. Color Control Card;
7. concise layer descriptions;
8. validation summary.

### 14.2 Naming

Suggested filenames:

```text
framedna-a-environment.<ext>
framedna-b-atmosphere.<ext>
framedna-c-primary-subject.<ext>
framedna-d-narrative-relationship.<ext>
framedna-e-state-transition.<ext>
framedna-color-control-card.<ext>
framedna-validation.md
```

An implementation MAY use different names but MUST preserve unambiguous layer labels.

### 14.3 Image Consistency

All narrative layers MUST use:

- the same dimensions;
- the same aspect ratio;
- the same orientation;
- consistent color management;
- an unchanged camera unless explicitly overridden.

The default interchange profile is:

- PNG for lossless narrative frames and control cards;
- embedded or explicitly declared sRGB color space;
- identical pixel dimensions for all narrative layers;
- UTF-8 Markdown or JSON for textual metadata.

An implementation MAY use another format or color space when requested, but MUST declare it and use it consistently.

### 14.4 Layer Description

Each layer SHOULD be accompanied by:

- layer name;
- semantic purpose;
- elements introduced;
- locks applied;
- known inference or limitation.

### 14.5 Optional Metadata

An implementation MAY provide structured metadata for:

- camera and lens description;
- lock matrix;
- subject identity records;
- palette values;
- layer dependencies;
- validation results;
- provenance of user-supplied references.

Metadata is optional in v1.0 and MUST NOT replace the visual deliverables.

For public or shared outputs, metadata SHOULD also record:

- source-image rights status;
- reference-image rights status;
- whether human likeness references were supplied;
- generation model or implementation when disclosure is permitted;
- declared Conformance Profile.

### 14.6 Honest Omission

When Layer D or E is unsupported, the implementation MUST omit it and state why. It MUST NOT return a duplicate, filler frame, or invented event under the missing label.

## 15. Implementation Guidance

This section is informative.

A ChatGPT Skill or other agent implementation based on FrameDNA SHOULD:

- trigger when a user requests layered reconstruction of a cinematic still;
- inspect all supplied images before proposing a layer plan;
- explain material ambiguity before generating affected layers;
- generate actual deliverables rather than stopping after analysis when generation is requested;
- keep the Color Control Card separate;
- validate every output;
- retry only failed layers;
- avoid exposing provider-specific prompt syntax unless requested.

Model-specific implementations MAY translate locks and layers into prompts, masks, reference weights, control images, compositing passes, or other native mechanisms.

## 16. Contribution Notes

FrameDNA is intended to evolve through open review and implementation evidence.

### 16.1 Useful Contributions

Contributions are especially welcome in the form of:

- counterexamples to the five-layer model;
- continuity variables missing from the lock matrix;
- clearer identity-decoupling language;
- color-role improvements;
- reproducible drift tests;
- implementation reports across different image models;
- accessible examples using licensed, public-domain, or contributor-owned imagery;
- translations that preserve normative meaning.

### 16.2 Proposal Requirements

A normative change proposal SHOULD include:

1. the problem;
2. a concrete example;
3. the proposed language;
4. compatibility impact;
5. validation criteria.

New requirements SHOULD be model-agnostic and testable through observable output.

### 16.3 Review Questions

Reviewers are invited to evaluate:

1. Does the A–E layer model cover the intended class of cinematic stills?
2. Are the boundaries between subject, relationship, and state transition clear?
3. Are the Critical locks sufficient to prevent structural drift?
4. Does Identity Decoupling preserve narrative value without reproducing identity?
5. Are the color roles broadly applicable?
6. Does the Hallucination Policy handle unknown regions without excessive suppression?
7. Can validation findings be reproduced across different models?
8. Which requirements are difficult to implement without becoming provider-specific?

### 16.4 Compatibility

Implementations that extend FrameDNA SHOULD:

- declare the extension name and version;
- identify which behavior is core and which is additional;
- preserve all v1.0 MUST requirements;
- avoid presenting provider-specific behavior as part of the core specification.

### 16.5 Licensing and Examples

The specification SHOULD be published under a permissive documentation-compatible license chosen by the maintainers. The reference repository for this release candidate uses Apache-2.0 unless replaced by an explicit maintainer decision.

Example source images and generated outputs MUST include clear usage rights. Contributors MUST NOT submit unlicensed film stills, private likenesses, or other material they lack permission to redistribute.

Every public example MUST include a short provenance record covering:

- source creator or owner;
- license or permission basis;
- whether the source may be redistributed;
- whether generated derivatives may be redistributed;
- any required attribution;
- human-likeness consent when applicable.

An example with unknown or unverified redistribution rights MUST remain outside the public repository.

## 17. Design Summary

FrameDNA v1.0-rc.2 defines a disciplined path from a finished cinematic still to a layered visual reconstruction:

```text
Read the frame
    ↓
Separate its visual functions
    ↓
Lock what defines continuity
    ↓
Decouple performer identity
    ↓
Generate only supported layers
    ↓
Validate observable drift
    ↓
Deliver the sequence and its color system
```

The governing principle remains:

> **Preserve the DNA of the frame, not the identity of the performer.**

---

**FrameDNA Specification v1.0-rc.2**

This document is designed for public review, GitHub publication, and use as the normative foundation for model-specific implementations, including ChatGPT Skills.
