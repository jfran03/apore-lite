# Classifying Improper Integrals

## Definition
There are two types of improper integral: an unbounded *interval* (Type I) or an unbounded *function* (Type II).
> Source: Math 275 Week 11 Complete Notes.pdf

An integral is improper if the interval is infinite or the integrand is unbounded somewhere on the interval.
> Source: Math 275 Week 11 Problems.pdf

## Key Concepts
- **Type I:** integrals of the form ∫ₐ^∞ f(x) dx, ∫₋∞ᵇ f(x) dx, ∫₋∞^∞ f(x) dx. See [Type I](type-i-improper-integrals.md).
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Type II:** these occur when f(x) has a vertical asymptote somewhere in [a, b]. See [Type II](type-ii-improper-integrals.md).
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Look inside the interval:** if all intervals are finite, look for vertical asymptotes *inside* the interval of integration. An asymptote outside the interval does not make the integral improper.
  > Source: Math 275 Week 11 Problems.pdf
- **Improper at both ends / several problem points:** an integral can be both Type I and Type II. Split it so each piece has exactly one problem, and take a separate limit for each. The whole integral converges only if every piece converges.
  > Source: Math 275 Week 11 Problems.pdf, MATH275-Week12-Lecture-Notes.pdf

## Examples
- **Classify (do not evaluate):**
  - ∫₀^∞ e⁻ˣ/√x dx: both: Type II at 0, Type I at ∞.
  - ∫₀² dx/(x − 1): Type II at x = 1, inside the interval.
  - ∫₁² dx/x: proper.
  - ∫₋∞^∞ dx/(1 + x²): Type I at both ends.
  > Source: Math 275 Week 11 Problems.pdf
- **Which is improper? (M5):** of ∫₀¹ dx/(x + 1), ∫₁² ln x dx, ∫₀^{π/4} tan x dx, ∫₋₁¹ e^{−x²} dx, ∫₀² dx/(x − 1), only the last is improper: 1/(x − 1) is unbounded at x = 1, which lies in [0, 2]. For 1/(x + 1) the problem point x = −1 is outside [0, 1]; ln x is fine on [1, 2]; tan x is unbounded only at π/2, outside [0, π/4].
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀^∞ dx/(√x(1 + x)):** improper at both ends. Substitute u = √x, dx = 2u du: ∫₀^∞ 2 du/(1 + u²) = 2 · π/2 = π. (Strictly, split at x = 1 and take two limits; both parts converge.)
  > Source: Math 275 Week 11 Problems.pdf

## Related Topics
- [Type I Improper Integrals](type-i-improper-integrals.md)
- [Type II Improper Integrals](type-ii-improper-integrals.md)
