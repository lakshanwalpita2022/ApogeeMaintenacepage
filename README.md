# Apogee Automation Systems — Maintenance Page

An animated "maintenance in progress" landing page for **Apogee Automation Systems**,
themed around industrial automation.

## Features

- Self-contained single file (`index.html`) — no build step, no external dependencies
- Hand-built SVG factory scene: articulating robot arm with welding sparks, interlocking
  gears, a running conveyor belt, a pumping piston, a signal stack light, and a background
  factory with drifting smoke
- Animated hazard-stripe borders, blueprint grid backdrop, and a drifting scanline
- Live upgrade progress bar with a synced percentage counter
- Recreated Apogee logo as inline SVG (crisp at any size)
- Fully responsive (desktop + mobile) and honors `prefers-reduced-motion`

## Usage

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customize

- **Contact email** — `help@apogeeautomation.lk` in the contact card
- **Downtime estimate** — the "~2 hours" info card
- **Progress** — the `72%` target in the `.fill` CSS rule and the counter script
