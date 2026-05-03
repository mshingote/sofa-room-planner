# 3D Sofa Room Planner

**Live Demo:** [https://mshingote.github.io/sofa-room-planner/](https://mshingote.github.io/sofa-room-planner/)

Free browser-based tool to visualize sofa placement in a room before buying. Enter your room and sofa dimensions in inches, drag sofas to position them, and check wall clearance — all in interactive 3D.

## Features

- **3D room with L-shaped walls** — back wall + side wall with configurable dimensions
- **Two sofas** — 3-seater and 2-seater with independent sizing and positioning
- **Drag & drop** — click and drag sofas to reposition; arrow keys for precise nudging
- **Collision detection** — sofas cannot overlap or pass through walls
- **Measurement grid** — 1-inch lines on floor and walls, numbered every 5 inches
- **Ruler strips** — per-sofa edge rulers showing distance from corner walls
- **Wall clearance indicator** — real-time gap measurement to nearest wall
- **Rotate & snap** — 90° rotation, snap-to-wall, center-on-wall, and corner placement

## Usage

Open `index.html` in any modern browser with WebGL support. No server, build step, or signup required.

**Controls:**
| Action | Input |
|--------|-------|
| Rotate view | Left-drag on empty space |
| Pan camera | Right-drag |
| Move sofa | Left-drag on sofa / Arrow keys |
| Fast move | Shift + Arrow (5" steps) |
| Zoom | Scroll wheel |

## Tech Stack

- [Three.js](https://threejs.org/) r128 — 3D rendering
- [Bootstrap 5](https://getbootstrap.com/) — UI panel styling
- [jQuery 3](https://jquery.com/) — DOM interaction
- Vanilla JavaScript — all logic in a single self-contained HTML file

## Common Sofa Sizes (reference)

| Type | Length | Depth | Height |
|------|--------|-------|--------|
| 3-seater | 84–90" | 35–40" | 30–36" |
| 2-seater / loveseat | 52–68" | 30–36" | 28–34" |

## License

MIT
