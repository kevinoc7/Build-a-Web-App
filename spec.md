# Roller Coaster Designer

## 1. Purpose

This app lets students draw and ride an idealized roller coaster while exploring conservation of energy and normal acceleration. It shows where a car speeds up, slows down, rolls back, or exceeds the assignment's g-force limits. It is an educational physics visualization, not a safety certification or engineering design tool.

## 2. Inputs

- **Track:** a fixed set of 11 control points displayed on a `900 × 420` logical-pixel canvas. The user drags each point vertically; horizontal point positions stay evenly spaced so the track proceeds left to right. Control-point screen `x` and `y` are in pixels (`px`); `y` is clamped between 65 and 365 px. The default centerline point coordinates are `(70,125)`, `(145,140)`, `(220,175)`, `(295,215)`, `(370,240)`, `(445,250)`, `(520,245)`, `(595,225)`, `(670,205)`, `(745,190)`, `(820,185)` px. A smooth Catmull–Rom curve passes through the points.
- **Initial state:** car begins at rest at the left endpoint; track geometry defines all subsequent elevations.
- **Friction:** rolling-friction coefficient `μ`, dimensionless, default `0.015`, range `0–0.10`, adjusted by slider.
- **Air drag:** coefficient `k`, units `m⁻¹`, default `0.003`, range `0–0.02`, adjusted by slider.
- **Ride controls:** Play, Pause, and Reset.
- **Saved designs:** user can save and load track points and feature settings as a JSON file.

Track coordinates use the fixed scale `0.10 m/px`. World `x` increases to the right; world `y` is upward, so world `y = -screenY × 0.10 m/px`. Gravity is `g = 9.81 m/s²`.

## 3. Calculations

The spline is sampled along arc length `s` in meters. The tangent angle `θ` is measured counterclockwise from horizontal, and signed curvature `κ = dθ/ds` is positive at a valley and negative at a crest. Car speed `v` starts at zero. Along the track, the tangential acceleration model is `aₜ = -g sin(θ) - μg cos(θ) sign(v) - k v|v|`, with rolling friction opposing motion and quadratic air drag. The app integrates this equation in time for the animated ride. A separate forward energy profile estimates whether the car can reach the next rising section.

The normal g-force shown is `n = cos(θ) + v²κ/g`, in multiples of standard gravity. A ride fails if it cannot continue over an uphill section and rolls back, if `n > 4`, or if `n < -1`. Failure location is marked on the track and charts. Speed is shown in both meters per second and miles per hour (`1 m/s = 2.23694 mph`).

## 4. Outputs

- Smooth editable track, moving car, start marker, and failure marker.
- Live car speed (`m/s` and `mph`) and vertical normal g-force (`g`).
- Speed-versus-distance and g-force-versus-distance plots, labeled with units.
- Ride state: ready, running, paused, complete, rolled back, or failed for g-force.
- Predicted forward speed/g-force curves and their first failure point, even before the ride is played.

## 5. Look and feel

Use a responsive, single-page browser layout with a dark navy header, clear control panel, a large high-contrast track canvas, two smaller plots, and compact metric cards. Dragging a control point redraws the spline and recomputes predictions immediately. Play animates the car; Pause preserves its position; Reset returns it to the start. The default track and feature settings load on page open. At narrow widths, controls and plots stack vertically and remain touch-friendly.

## 6. Validation

**Hand-check case:** draw a straight, frictionless track with a 4.00 m vertical drop from rest. Conservation of energy gives `v = sqrt(2gΔh) = sqrt(2 × 9.81 × 4) = 8.859 m/s = 19.82 mph` at the bottom. For a valley with `R = 20.0 m`, the expected normal g-force is `n = 1 + v²/(gR) = 1.400 g`. The drag coefficient and rolling friction are both set to zero.

The calculation is checked against the direct equation at a circular valley: `n = 1 + v²/(gR)`. A property check confirms that when both loss settings are zero, calculated speed depends on elevation drop and is unchanged by the horizontal distance traveled along a frictionless straight segment. Browser-runtime checks also cover both g-force failure thresholds and energy-shortfall detection.

| Case | Expected | Actual | Result |
|---|---|---|---|
| Frictionless 4.00 m drop from rest | `8.859 m/s` and `19.82 mph` | `8.8589 m/s`; `19.8168 mph` | Pass |
| Valley, `R = 20.0 m`, speed from the 4.00 m drop | `1.400 g` | `1.4000 g` | Pass |
| Frictionless straight track with same endpoints but different horizontal run | Equal bottom speed | `8.8588938361 m/s` and `8.8588938361 m/s` (difference < `5e-14 m/s`) | Pass |
| Uphill crest above available starting energy | Car cannot reach crest and rolls back | Energy shortfall detected at `s = 0.1692 m` on a track rising above its start | Pass |
| Tight valley above the positive force limit | Failure when `n > 4 g` | Failure detected at `4.5629 g`, `s = 18.6070 m` | Pass |
| Crest below the negative force limit | Failure when `n < -1 g` | Failure detected at `-1.1115 g`, `s = 41.0157 m` | Pass |
| Default losses versus frictionless at the same track location | Nonzero friction and drag reduce speed | At `s ≈ 25 m`, `13.4830 m/s` frictionless and `12.8325 m/s` with `μ = 0.015`, `k = 0.003 m⁻¹` | Pass |
| JSON design round trip and invalid file | Restore track and settings; reject unsupported version without changing the current design | Valid file restored point `(220,187)`, `μ = 0.042`, `k = 0.009 m⁻¹`; version `9` was rejected and prior values retained | Pass |

These values were checked against the browser app's calculation functions with friction and air drag set to zero except for the loss-comparison case. The visible default-track ride was also played through to completion; dragging a control point changed the spline, Pause preserved the moving car, and Reset returned it to the start. JSON import/export, error reporting, and retention of the last valid design were checked in a local browser session.

## 7. Out of scope

- Real train geometry, wheel/rail contact, banking, lateral g-force, braking systems, launches, loops, and 3D tracks.
- Track construction tolerances, material strength, passenger restraint design, and regulatory or professional safety approval.
- Variable mass, lift chains, powered launches, wind, weather, and statistically realistic ride dynamics.
- Arbitrary x-coordinate editing, inserting/removing control points, and multi-car trains.

## Features

1. **User-designed feature — save and load coaster designs:** store the control-point heights plus friction and drag settings in portable JSON files, so users can preserve and share a track.
2. **Tunable rolling friction and air drag:** let users explore how energy losses change speed, g-force, and whether a later hill is reachable.

Both features are implemented after the must-have validation stage. Feature 1 saves a versioned `coaster-lab-track` JSON document containing the fixed-x control-point list and both condition settings. Loading validates the format, point coordinates, and coefficient ranges; invalid files show an inline error and leave the current design untouched. Feature 2's sliders use the input ranges above; changing either value resets the ride and recomputes the predicted curves.

## Platform

- Single-file HTML/CSS/JavaScript app in `index.html`.
- Runs in a current desktop or mobile browser without installation, network access, build tooling, or external libraries.
- Canvas 2D handles the track, car, and plots; browser file dialogs are used for JSON import/export.
