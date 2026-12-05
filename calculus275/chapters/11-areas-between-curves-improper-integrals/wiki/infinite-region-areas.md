# Areas of Infinite Regions

## Definition
The area of a region that extends to infinity (an infinite interval, or a graph that is unbounded near a point) is an improper integral of (top − bottom); the area is finite exactly when that improper integral converges.
> Source: Math 275 Week 11 Problems.pdf, MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **Treat each problem point independently:** split so that each piece has one problem (e.g. 0 and ∞), and require each limit to be finite.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **Finite area between two curves with infinite areas:** the area between two graphs can be finite even when each graph alone encloses infinite area.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **Not always finite:** if ∫ (top − bottom) diverges, the area is infinite.
  > Source: Math 275 Week 11 Problems.pdf

## Examples
- **A singularity inside a bounded region:** area under y = |x − 1|^{−2/3} between x = −7 and x = 2. The graph is unbounded at 1. On the left put u = 1 − x, so du = −dx; on the right put u = x − 1. The two distances to the outer endpoints are 8 and 1. Left-hand area = lim_{a↑1} ∫₋₇ᵃ (1 − x)^{−2/3} dx = lim [3u^{1/3}] from 1 − a to 8 = 6. Independently, right-hand area = lim_{b↓1} ∫ᵦ² (x − 1)^{−2/3} dx = lim [3u^{1/3}] from b − 1 to 1 = 3. Both limits are finite (as the near-zero power test predicts since 2/3 < 1), and the integrand is nonnegative. Total area 9.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **A finite area between two infinite graphs:** area between y = 1/√x and y = 1/√(x + 1) for x > 0. The first graph is higher. Split at 1 to treat 0 and ∞ independently. A primitive of the difference is H(x) = 2(√x − √(x + 1)). H(0⁺) = −2, and rationalization gives H(x) = −2/(√x + √(x + 1)) → 0 as x → ∞. Both limits are finite, so A = (H(1) − (−2)) + (0 − H(1)) = 2.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **Between y = 1/x² and y = 1/x³ for x ≥ 1:** ∫₁^∞ (x⁻² − x⁻³) dx = 1 − ½ = ½.
  > Source: Math 275 Week 11 Problems.pdf
- **Between y = e⁻ˣ and y = e^{−2x} for x ≥ 0:** ∫₀^∞ (e⁻ˣ − e^{−2x}) dx = 1 − ½ = ½.
  > Source: Math 275 Week 11 Problems.pdf
- **Between y = 1/x and y = 1/x² for x ≥ 1:** ∫₁^∞ (1/x − 1/x²) dx diverges, since ∫₁ᴿ dx/x → ∞ while ∫₁ᴿ dx/x² → 1. The area is infinite.
  > Source: Math 275 Week 11 Problems.pdf
- **Finite vs. infinite area under a single curve:** the area under y = 1/x on [1, ∞) is infinite, while the area under y = 1/x² is finite.
  > Source: Math 275 Week 11 Complete Notes.pdf

## Related Topics
- [Area Between Curves (Vertical Slices)](area-between-curves.md)
- [Type I Improper Integrals](type-i-improper-integrals.md)
- [Type II Improper Integrals](type-ii-improper-integrals.md)
- [p-Integrals (The Two Power Tests)](p-integrals.md)
