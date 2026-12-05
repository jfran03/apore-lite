# Area Between Curves (Vertical Slices)

## Definition
**Theorem (area between two curves):** If f(x) ≤ g(x) on [a, b], with both f and g continuous, the (absolute) area contained between f(x) and g(x) is
∫ₐᵇ (g(x) − f(x)) dx ("big minus small").
More generally, the area (a nonnegative quantity) between f(x) and g(x) on [a, b] is
∫ₐᵇ |f(x) − g(x)| dx.
> Source: Math 275 Week 11 Complete Notes.pdf

A vertical slice of width dx has height y_top − y_bottom. Thus for continuous curves on [a, b] the area is ∫ₐᵇ |f(x) − g(x)| dx. To remove the absolute value, find the intersections and determine the sign of f − g between consecutive intersections.
> Source: MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **Procedure:**
  1. Sketch the curves and find where they intersect. If no interval is given, a and b are the outermost intersection points.
  2. On each piece between intersections, decide which curve is bigger.
  3. Add up ∫ (big − small) dx over the pieces.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Curves that cross: split at the intersections.** If the curves cross at c and d (a < c < d < b), with g on top on [a, c] and [d, b] and f on top on [c, d], the area is ∫ₐᶜ (g − f) dx + ∫꜀ᵈ (f − g) dx + ∫ᵈᵇ (g − f) dx.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Signed areas cancel:** a single integral of (top − bottom) taken across a crossing point is not the area, because the pieces with opposite sign cancel. Area needs top minus bottom on each piece.
  > Source: Math 275 Week 11 Problems.pdf
- **Factoring the difference** is a way to find intersections and signs at once: e.g. sin(2x) − sin x = sin x(2 cos x − 1).
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **Symmetry** can halve the work when the region is symmetric (e.g. the region between y = |x| and y = 2 − x² is symmetric about the y-axis).
  > Source: Math 275 Week 11 Problems.pdf

## Examples
- **One curve on top (Example 1.1):** area bounded by y = x³ + 2, y = 1 and x = 2. The right endpoint is 2. The left is the intersection of y = x³ + 2 and y = 1: x³ + 2 = 1, so x³ = −1 and x = −1. Area = ∫₋₁² (x³ + 2 − 1) dx = [¼x⁴ + x] from −1 to 2 = (4 + 2) − (¼ − 1) = 27/4.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Curves that cross (Example 1.2):** area bounded by y = x² + 8, y = 3x², x = −3 and x = 3. Intersections: x² + 8 = 3x² ⟺ 4 = x² ⟺ x = ±2. Area = ∫₋₃⁻² (3x² − (x² + 8)) dx + ∫₋₂² (x² + 8 − 3x²) dx + ∫₂³ (3x² − (x² + 8)) dx = ∫₋₃⁻² (2x² − 8) dx + ∫₋₂² (8 − 2x²) dx + ∫₂³ (2x² − 8) dx = 14/3 + 64/3 + 14/3 = 92/3.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Two sine curves over a half-period:** total area between y = sin x and y = sin(2x) on 0 ≤ x ≤ π. sin(2x) − sin x = sin x(2 cos x − 1); the curves meet where sin x = 0 or cos x = ½, giving 0, π/3, π. On (0, π), sin x > 0 while 2 cos x − 1 changes from positive to negative at π/3. With H(x) = −cos(2x)/2 + cos x (an antiderivative of sin(2x) − sin x), H(0) = ½, H(π/3) = ¾, H(π) = −3/2. Reversing the order of the curves on the second interval: A = [H] from 0 to π/3 − [H] from π/3 to π = (¾ − ½) + (¾ + 3/2) = 5/2.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **y = x and y = x² on [0, 1]:** x ≥ x² on [0, 1], so the area is ∫₀¹ (x − x²) dx = ½ − ⅓ = 1/6.
  > Source: Math 275 Week 11 Problems.pdf
- **y = 4 − x² and the x-axis:** the curve meets the axis at ±2: ∫₋₂² (4 − x²) dx = 16 − 16/3 = 32/3.
  > Source: Math 275 Week 11 Problems.pdf
- **y = eˣ and y = x on [0, 1]:** eˣ > x, so ∫₀¹ (eˣ − x) dx = e − 1 − ½ = e − 3/2.
  > Source: Math 275 Week 11 Problems.pdf
- **y = sin x and y = cos x on [0, π/4]:** cos x ≥ sin x there: [sin x + cos x] from 0 to π/4 = √2 − 1.
  > Source: Math 275 Week 11 Problems.pdf
- **y = x² − 2x and y = x:** intersections x² − 2x = x at x = 0, 3, and x is on top: ∫₀³ (3x − x²) dx = 27/2 − 9 = 9/2.
  > Source: Math 275 Week 11 Problems.pdf
- **y = x² and y = 2x (M1):** the curves meet where x² = 2x, at x = 0 and x = 2. Between them the line is on top (at x = 1: 2 > 1), so the area is ∫₀² (2x − x²) dx = [x² − x³/3] from 0 to 2 = 4 − 8/3 = 4/3. (8/3 is the area under the parabola alone.)
  > Source: Math 275 Week 11 Problems.pdf
- **y = x³ and y = x:** the curves cross at x = −1, 0, 1. x³ ≥ x on [−1, 0] and x ≥ x³ on [0, 1]; each piece has area ¼, so the total is ½. ∫₋₁¹ (x − x³) dx = 0: the signed areas cancel.
  > Source: Math 275 Week 11 Problems.pdf
- **y = |x| and y = 2 − x²:** they meet at x = ±1. By symmetry: 2∫₀¹ (2 − x² − x) dx = 2(2 − ⅓ − ½) = 7/3.
  > Source: Math 275 Week 11 Problems.pdf
- **y = x³ − x and y = 3x (M11):** the curves meet where x³ − x = 3x, i.e. x(x² − 4) = 0: x = −2, 0, 2. On (0, 2) the line is on top, and on (−2, 0) the cubic is on top. On (0, 2): ∫₀² (4x − x³) dx = 8 − 4 = 4. By symmetry the other piece also has area 4, so the total is 8. The single integral ∫₋₂² (4x − x³) dx equals 0, because the two pieces cancel.
  > Source: Math 275 Week 11 Problems.pdf
- **Equal-area horizontal line:** find c so that y = c divides the region between y = 4 − x² and the x-axis into two equal parts. The total area is 32/3. The part above y = c lies between x = ±√(4 − c) and has area ∫ (4 − c − x²) dx = (4/3)(4 − c)^{3/2}. Set this to 16/3: (4 − c)^{3/2} = 4, so c = 4 − 4^{2/3} = 4 − 2∛2 ≈ 1.48.
  > Source: Math 275 Week 11 Problems.pdf

## Common Misconceptions
- **Integrating across a crossing point:** ∫₋₁¹ (x − x³) dx is not the area between y = x³ and y = x; it equals 0 because the signed areas cancel. Likewise ∫₋₂² (4x − x³) dx = 0 is not the area between y = x³ − x and y = 3x.
  > Source: Math 275 Week 11 Problems.pdf
- **Reporting the area under one curve:** for y = x² and y = 2x, 8/3 is the area under the parabola alone, not the area between the curves (4/3).
  > Source: Math 275 Week 11 Problems.pdf

## Related Topics
- [Area Between Curves (Horizontal Slices)](horizontal-slices.md)
- [Areas of Infinite Regions](infinite-region-areas.md)
