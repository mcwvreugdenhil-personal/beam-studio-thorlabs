# Beam Studio — Thorlabs breadboard study

Interactive browser illustration of a green laser, two achromatic lenses and a beam block on a metric breadboard.

This repository contains only the deployable viewer, bundled Three.js, web-ready model and rendered preview.
There is no build step or external runtime CDN. GitHub Pages serves the main branch root.

## Limitations

- Manufacturer-derived CAD, simplified additional M6 screws, schematic beam/pulse animation.
- Web model uses Meshopt compression and 16-bit position quantization; source CAD is unchanged.
- Not an optically validated, order-ready or laser-safety-certified design.
- Fixed AD11F/SM1NT/SMR1/M source support; no kinematic source steering.
- Public model geometry is downloadable; hiding download controls does not protect it.
- No source STEP library, engineering BOM, backups, internal handover or personal contact data is included.
- See THIRD_PARTY_NOTICES.txt for third-party notices. No blanket license is granted to vendor CAD.

Open the published GitHub Pages URL in a modern WebGL-enabled browser. Opening index.html directly from disk will not load the model.
