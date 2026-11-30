# Roller Coaster Designer

Draw a smooth track, simulate a coaster car under gravity, and inspect its speed and vertical g-force along the ride. Tune rolling friction and air drag to explore energy losses, and save/load designs as JSON. The app is a single-file web app in `index.html`; open it in a modern browser or serve this folder locally.

The simulation is an educational idealized model, not a safety certification or substitute for professional engineering.

## Run

Open `index.html` in a browser. No packages, network access, or build step are needed. Use **Save track** to download a JSON design and **Open track** to import one.

## Validate

Use the no-friction validation described in `spec.md`: speed at the bottom of a drop is `v = sqrt(2 g Δh)`, and normal g-force at a valley is `n = 1 + v²/(gR)`. Run the app and record measured versus expected values before submission.
