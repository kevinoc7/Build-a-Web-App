# Prompt Log

| Request | Change made | Outcome |
|---|---|---|
| “ready go” with the desktop-app assignment; selected Option A to port Beam Designer. | Inspected the source and started project scaffolding. | Superseded before implementation when a new assignment brief was provided. |
| “ready go” with the new assignment screenshots identifying Roller Coaster Designer. | Pivoted the project to the browser-based roller coaster simulator; wrote the first-draft spec and updated project instructions and README. | First-draft specification committed. |
| “ready go” to continue the Roller Coaster Designer assignment. | Revised the spec to include the seven required sections, platform details, validation cases, and two planned features (including the user-designed JSON save/load). | Revised spec committed; implementation followed in staged commits. |
| Continue through the assignment workflow one stage at a time. | Added the responsive track-editor mockup with placeholder track, ride controls, readouts, condition sliders, and chart panels. | Mockup stage committed; physics and interactions were placeholders. |
| Continue through the assignment workflow one stage at a time. | Replaced the mockup with an editable spline track, gravity/curvature calculations, ride animation and controls, speed/g-force plots, and predicted/actual failure markers. Tuned the opening track to remain inside the g-force limits. | First working version committed; browser validation followed. |
| Continue through the assignment workflow one stage at a time. | Checked the 4 m energy case, 20 m valley g-force, horizontal-run invariance, positive/negative force-limit failures, energy shortfall, drag editing, pause/reset, and a complete default ride in the browser. Recorded actual values in `spec.md`. | All six calculation/failure cases and the interactive ride checks passed. |
| Add the first planned feature after validation. | Added rolling-friction and air-drag sliders; changing either recalculates the speed/g-force profiles and resets an active ride. | Browser checks confirmed reduced predicted speed under losses, updated slider labels, and reset behavior; no console errors. |
