# Area Between Curves (Horizontal Slices)

## Definition
If both boundaries give x as a function of y, try a horizontal slice: its width is x_right − x_left and its thickness is dy. The bounds of integration are now y-coordinates.
> Source: MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **When to integrate with respect to y:** when, with respect to x, the lower (or upper) boundary changes partway across the region, so the x-integral must be split into two pieces, while with respect to y the right and left boundaries are each a single curve.
  > Source: Math 275 Week 11 Problems.pdf
- **Finding the y-bounds:** set the two expressions for x equal and solve for y; the intersection heights are the bounds.
  > Source: MATH275-Week12-Lecture-Notes.pdf, Math 275 Week 11 Problems.pdf
- **Deciding which curve is on the right:** compute x_right − x_left between the intersection heights and check its sign (factoring helps).
  > Source: MATH275-Week12-Lecture-Notes.pdf

## Examples
- **A lens bounded by two sideways parabolas:** area enclosed by x = 5 − y² and x = (y − 1)². Equating: 5 − y² = y² − 2y + 1, or (y − 2)(y + 1) = 0. The intersection heights are −1 and 2 (points (4, −1) and (1, 2)). Between them, (5 − y²) − (y − 1)² = 2(2 − y)(y + 1) > 0, so x = 5 − y² stays on the right and a single horizontal integral suffices. Width 4 + 2y − 2y², so A = ∫₋₁² (4 + 2y − 2y²) dy = [4y + y² − (2/3)y³] from −1 to 2 = 20/3 − (−7/3) = 9.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **x = y² and x = y + 2:** intersections y² = y + 2 at y = −1, 2; the right curve is x = y + 2. ∫₋₁² (y + 2 − y²) dy = 9/2. With respect to x, the lower boundary changes at x = 1, so you would need two integrals.
  > Source: Math 275 Week 11 Problems.pdf
- **x = y² and y = x − 6 (M7):** integrate with respect to y: the right boundary is always the line x = y + 6 and the left boundary is always the parabola x = y². They meet where y² = y + 6, that is, y = −2 and y = 3. Area = ∫₋₂³ (y + 6 − y²) dy = [y²/2 + 6y − y³/3] from −2 to 3 = 27/2 − (−22/3) = 125/6. With respect to x the region would have to be split into two pieces.
  > Source: Math 275 Week 11 Problems.pdf
- **y = √x, y = x − 2 and the x-axis:** with respect to y, x runs from y² to y + 2 for 0 ≤ y ≤ 2: ∫₀² (y + 2 − y²) dy = 2 + 4 − 8/3 = 10/3. With respect to x: ∫₀² √x dx + ∫₂⁴ (√x − (x − 2)) dx.
  > Source: Math 275 Week 11 Problems.pdf

## Related Topics
- [Area Between Curves (Vertical Slices)](area-between-curves.md)
