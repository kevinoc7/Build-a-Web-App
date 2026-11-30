# Roller Coaster Designer — First-Draft Specification

Draw a roller coaster track and simulate a car rolling from the first hill under gravity. The app should show the car's speed and vertical g-force as it travels, and identify an unsafe ride or a hill it cannot reach.

The user edits track points on a canvas. A smooth curve connects those points. The car starts at rest at the first hill's crest. The app shows a track drawing, moving car, speed, g-force, and where a failure happens.

For an initial validation case, with no friction, a car released from rest has speed `v = sqrt(2 g Δh)` after dropping height `Δh`. At a valley with radius of curvature `R`, the expected normal g-force is `n = 1 + v²/(gR)`.

The initial app will focus on a simple editable track and idealized gravity-based motion. Advanced track design, detailed vehicle dynamics, and certification are outside the first draft.
