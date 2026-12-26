# Research map for single-plane-wave inverse scattering

This is the English research map for the three public construction projects
and two manuscript repositories. The
Chinese version is [README.zh.md](README.zh.md). The full English index is
[README.md](README.md).

The source repositories remain independent:

- [fpw-two-walls](https://github.com/holdonyb/fpw-two-walls) is the planar
  finite-array construction.
- [fpw-rotating-walls](https://github.com/holdonyb/fpw-rotating-walls) is the
  higher-dimensional rotating-wall construction. A single positive number of common components works for every dimension $n\ge3$ and illumination, with the geometry allowed to vary.
- [fpw-two-components](https://github.com/holdonyb/fpw-two-components) is the
  two-component ball-topology construction for every fixed dimension n≥2.
- [fpw-fixed-target-identifiability](https://github.com/holdonyb/fpw-fixed-target-identifiability)
  collects the fixed-target identifiability manuscript and its dedicated Lean 4
  interface formalization. Its dimension theorem concerns countable libraries under pairwise hypotheses. See [FPW.Tests](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/FPW/Tests.lean) and the [main-theorem audit](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/MAIN_THEOREM_AUDIT.md).
- [fpw-passive-wavefield-synthesis](https://github.com/holdonyb/fpw-passive-wavefield-synthesis)
  proves [local synthesis](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Passive/Synthesis.lean) in Lean 4 for every dimension $n\ge2$ and every finite derivative order, including the discrete Runge and passive realization theorems. The compact target set must have connected complement. See [Passive](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Passive.lean), [Audit](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Audit.lean), and the [unconditional boundary](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/UNCONDITIONAL_BOUNDARY.md).

Use [README.md](README.md) for the complete English map and
[README.zh.md](README.zh.md) for the complete Chinese map.
