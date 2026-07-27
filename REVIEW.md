# FrameDNA v1.0-rc.2 Peer Review

FrameDNA is requesting focused review before v1.0 is frozen.

## Core Questions

1. Do Layers A–E cover the intended class of cinematic stills?
2. Are fixed environment elements distinguishable from subject-dependent props?
3. Do the four subject classes cover human, object, workspace/system, and place-led frames?
4. When should a human interacting with a non-human Layer C subject enter Layer D?
5. Are Semantic, Structural, and Registered profiles honest and implementable?
6. Are the default Structural tolerances useful across different aspect ratios and models?
7. Does Identity Decoupling preserve narrative value without recreating a performer?
8. Does the Hallucination Policy preserve uncertainty without suppressing necessary reconstruction?
9. Are the color roles sufficiently general?
10. Which requirements accidentally depend on one model or tool?
11. Do protected-background checks catch high-salience landmark drift?
12. Do the lighting checks reject independently lit subjects and unsupported light under occluders?
13. Does the declared depth stack prevent occlusion reversals and contradictory scale?

## Useful Review Evidence

- one source still and proposed layer plan;
- generated or composited outputs;
- declared Conformance Profile;
- validation measurements;
- model and workflow description;
- observed failures;
- source and output rights status.

Feedback should distinguish a specification problem from a limitation of one implementation.

The rc.2 continuity additions were exercised successfully in eight user-verified iterations. Reproducible artifacts and cross-model confirmation remain welcome.
