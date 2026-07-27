# FrameDNA

**An open, model-agnostic specification for reconstructing cinematic storytelling from a single still image.**

> Preserve the DNA of the frame, not the identity of the performer.

FrameDNA decomposes a finished still into a controlled sequence of visual layers:

```text
A — Environment
B — Atmosphere
C — Primary Subject
D — Narrative Relationship
E — State Transition
```

Layers A–C are required. D and E are generated only when the source or user request supports them. Every sequence also includes an independent Color Control Card and validation summary.

## Status

`v1.0-rc.2` is a release candidate published for peer review. It adds protected-background, coherent-lighting, and depth-order continuity requirements. It is suitable for implementation experiments but not yet a frozen standard.

## What FrameDNA Defines

- semantic layer ownership;
- camera, environment, subject, prop, light, depth-order, and color locks;
- human identity decoupling;
- human, object, system/workspace, and environmental subject classes;
- Semantic, Structural, and Registered conformance profiles;
- hallucination boundaries;
- failure recovery and layer-specific validation;
- output, color-space, provenance, and rights requirements.

Read the full [FrameDNA Specification](SPECIFICATION.md).

## Repository Structure

```text
FrameDNA/
├── README.md
├── SPECIFICATION.md
├── CONTRIBUTING.md
├── REVIEW.md
├── LICENSE
└── implementations/
    └── chatgpt-skill/
        └── framedna/
            ├── SKILL.md
            ├── agents/openai.yaml
            └── references/specification.md
```

The specification is the project. The ChatGPT/Codex Skill is one implementation.

## Install the Skill

Copy `implementations/chatgpt-skill/framedna` into your Codex skills directory:

```text
~/.codex/skills/framedna
```

Then invoke it explicitly:

```text
Use $framedna to decompose this still into Layers A–E and a separate color control card.
```

## Example Layer Ownership

For a tropical design studio:

- A: tropical room, fixed frame, ground, and spatial landmarks;
- B: sunlight, humidity, film density, and color grade;
- C: the coherent workstation system;
- D: a fictional designer operating that workstation;
- E: a supported change in the work state, if one exists.

## Examples and Image Rights

No image example is included in this release candidate. Public examples must use public-domain, permissively licensed, or contributor-owned sources with documented redistribution and derivative rights.

## Review

See [REVIEW.md](REVIEW.md) for the open peer-review questions. Reproducible counterexamples and cross-model implementation reports are especially useful.

## License

Licensed under [Apache-2.0](LICENSE).
