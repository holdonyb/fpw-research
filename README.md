# Single-Plane-Wave Inverse Scattering

**A research index for sound-soft obstacle scattering, exact far-field
nonuniqueness, and the corresponding Lean 4 formalizations.**

[中文入口](README.zh.md) · [English research map](README.en.md)

## The central question

Fix one incident plane wave

$$
u^{\mathrm i}(x)=e^{ikd\cdot x},\qquad k>0,\quad |d|=1.
$$

If the complex far field is measured in every observation direction, must the
bounded sound-soft obstacle be unique?

The public projects collected here give exact nonuniqueness constructions in
classes with several separated components. After $k$ and $d$ are prescribed, each
construction produces two different obstacles whose total fields agree
throughout the common exterior. Their scattered fields and complex far fields
therefore agree exactly.

## The three construction projects and two manuscript repositories

| Project | Dimension and geometry | Main result | Formal entry |
| --- | --- | --- | --- |
| [fpw-two-walls](https://github.com/holdonyb/fpw-two-walls) | Plane, $n=2$ | A finite common array of passive disks and two nested central Jordan domains | [FPW.counterexamples](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/FPW/Counterexample.lean) |
| [fpw-rotating-walls](https://github.com/holdonyb/fpw-rotating-walls) | Every fixed $n\ge3$ | A rotated two-wall apparatus with components of type $B^2\times S^{n-2}$ | [Rotating.all_dimensions](https://github.com/holdonyb/fpw-rotating-walls/blob/main/bridge/AllDimensions.lean) |
| [fpw-two-components](https://github.com/holdonyb/fpw-two-components) | Every fixed $n\ge2$ | Exactly two ball-topology components in each obstacle, with a common distant component | [DiskPair.all_dimensions](https://github.com/holdonyb/fpw-two-components/blob/main/Disk/AllDimensions.lean) |
| [fpw-fixed-target-identifiability](https://github.com/holdonyb/fpw-fixed-target-identifiability) | Research manuscript | Fixed-target almost-sure identifiability | [FPW.Tests](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/FPW/Tests.lean) · [main-theorem audit](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/MAIN_THEOREM_AUDIT.md) · [verify.ps1](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/verify.ps1) |
| [fpw-passive-wavefield-synthesis](https://github.com/holdonyb/fpw-passive-wavefield-synthesis) | Every fixed $n\ge2$ | Passive local wavefield synthesis at every finite derivative order | [Synthesis](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Passive/Synthesis.lean) · [Passive](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Passive.lean) · [Audit](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Audit.lean) · [unconditional boundary](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/UNCONDITIONAL_BOUNDARY.md) · [verify.ps1](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/verify.ps1) |

The projects are complementary. The planar project is the original finite
disk-array construction. The rotating project transfers that apparatus to
higher dimensions and keeps a fixed positive number of common components. The
ball-topology project gives a separate construction starting in dimension two
and makes the two-component count explicit.

The fixed-target project derives almost-sure identifiability and Hausdorff dimension statements for a countable library under pairwise hypotheses. It also gives finite-noise bounds. The dimension-zero claim for the uncountable physical class remains open.

The passive project proves local synthesis in Lean 4. For any fixed positive wavenumber and unit incident direction, a finite disjoint array of sound-soft balls approximates a local Helmholtz field and all its prescribed coordinate derivatives on a nonempty compact set with connected complement. The same array respects any prescribed positive clearance and the true exterior boundary trace. Both discrete Runge approximation and passive realization are proved. The theorem allows several layers of balls with different radii.

## Read by dimension

| Dimension | Available constructions |
| --- | --- |
| $n=2$ | [Planar disk array and nested Jordan domains](https://github.com/holdonyb/fpw-two-walls/blob/main/docs/paper.en.md) · [Exactly two ball-topology components](https://github.com/holdonyb/fpw-two-components/blob/main/docs/paper.en.md) |
| $n=3$ | [Rotated $B^2\times S^1$-type components](https://github.com/holdonyb/fpw-rotating-walls/blob/main/docs/paper.en.md) · [Exactly two ball-topology components](https://github.com/holdonyb/fpw-two-components/blob/main/docs/paper.en.md) |
| General fixed $n\ge3$ | [Rotating-wall route](https://github.com/holdonyb/fpw-rotating-walls/blob/main/docs/paper.en.md) · [Ball-topology route](https://github.com/holdonyb/fpw-two-components/blob/main/docs/paper.en.md) |

There exists a single positive integer $m$ such that for every $n\ge3$,
positive wavenumber and unit incident direction, the rotating construction gives a pair with exactly $m$ shared components. The theorem does not allow an arbitrary prescribed $m$. The ball-topology route has one
shared component and exactly two components in each obstacle. In both routes,
the pair may depend on the prescribed wavenumber and direction.

## What the constructions establish

For the relevant obstacle class, the formal statements include bounded open
obstacles with regular real-analytic boundaries, pairwise separated component
closures, connected exteriors, one prescribed unit plane wave, the Helmholtz
equation and zero Dirichlet trace, the genuine Sommerfeld condition, a
continuous complex far-field profile, and exact equality of the total field
and far field for the two obstacles.

The phrase “each component is homeomorphic to a ball” does not mean that the
whole obstacle is connected. The current counterexamples retain a common
component. The one-connected-component problem is a separate question and is
not claimed by these repositories.

## Lean 4 map

### Planar disk-array project

- [Physical contract](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/FPW/Contract.lean)
- [Independent statement](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/check/Neutral.lean)
- [Local matching theorem](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/check/LocalMatch.lean)
- [Forward-map well-definedness and non-injectivity](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/FPW/ForwardMap.lean)
- [Replay instructions](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/README.md)

### Rotating-wall project

- [Physical contract](https://github.com/holdonyb/fpw-rotating-walls/blob/main/lean/Rotating/Contract.lean)
- [Independent statement](https://github.com/holdonyb/fpw-rotating-walls/blob/main/lean/check/Neutral.lean)
- [Matching theorem](https://github.com/holdonyb/fpw-rotating-walls/blob/main/lean/check/Match.lean)
- [All-dimensions construction](https://github.com/holdonyb/fpw-rotating-walls/blob/main/bridge/AllDimensions.lean)
- [Fixed-count strengthening](https://github.com/holdonyb/fpw-rotating-walls/blob/main/supplement/CommonStatement.lean)
- [Verification record](https://github.com/holdonyb/fpw-rotating-walls/blob/main/docs/verification.md)

### Ball-topology two-component project

- [Ball-topology contract](https://github.com/holdonyb/fpw-two-components/blob/main/Disk/Contract.lean)
- [Independent total-field statement](https://github.com/holdonyb/fpw-two-components/blob/main/Review/Question.lean)
- [All dimensions and planar entry](https://github.com/holdonyb/fpw-two-components/blob/main/Disk/AllDimensions.lean)
- [Independent matching file](https://github.com/holdonyb/fpw-two-components/blob/main/Review/Match.lean)
- [Root audit program](https://github.com/holdonyb/fpw-two-components/blob/main/tools/Audit.lean)

All three projects pin Lean 4.31.0. Their repositories contain their own build
instructions, source trees, and verification records. The ball-topology
repository has an independently replayed root build covering its 444 Disk
modules, 3 review modules, and audited endpoint declarations.

## Papers and reading paths

- [Planar paper and readers](https://github.com/holdonyb/fpw-two-walls/tree/main/docs)
- [Planar full paper PDF](https://github.com/holdonyb/fpw-two-walls/releases/download/v1.2.0/Yin-Nonuniqueness-Planar-Scattering.pdf)
- [Rotating-wall paper and verification notes](https://github.com/holdonyb/fpw-rotating-walls/tree/main/docs)
- [Ball-topology paper in Chinese and English](https://github.com/holdonyb/fpw-two-components/tree/main/docs)
- [Planar research notes on candidate counts and one-sided tests](https://github.com/holdonyb/fpw-two-walls/blob/main/docs/notes.en.md)
- [Planar paper at arXiv:2612.35174](https://arxiv.org/abs/2612.35174)
- [Fixed-target almost-sure identifiability manuscript](https://github.com/holdonyb/fpw-fixed-target-identifiability)
- [Passive local wavefield synthesis manuscript](https://github.com/holdonyb/fpw-passive-wavefield-synthesis)

## Repository policy

This repository is an index. It does not replace or silently modify the three
source projects. Each linked project keeps its own paper title, code, Lean
toolchain, and verification history. The index is updated separately when a
source project changes.
