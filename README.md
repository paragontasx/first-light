# FIRST LIGHT

A scroll-driven cinematic ritual of one star's birth.

One self-contained HTML file. 144 raytraced frames (Blender 4.5 + Cycles + Metal) embedded as base64, rendered on a single canvas with smooth crossfading.

## How to view

Open `index.html` in any modern browser. Scroll to watch the star be born.

## What's inside

- 144 raytraced frames — dark → seed → accretion → ignition → afterlight
- Continuous frame blending on a canvas (no DOM layer flicker)
- Parallax zoom/pan driven by mouse and intensity
- HUD with phase indicator (I–V), progress rail, sound toggle
- WebAudio drone + ignition thump (opt-in)
- Film grain, vignette, ignition flash
- `prefers-reduced-motion` respected

## Rebuilding

The source files live in `raytraced/` (Blender scene + render scripts) and `single/` (HTML/CSS/JS templates + build script). To regenerate:

```bash
blender --background --python raytraced/render_anim.py
python3 single/build.py
```

## License

MIT
