# Pink & Gold Galaxy Christmas Tree · v17.6

A single-file WebGL2 remake of the Python (ModernGL) scene `purple_christmas_tree_fixed_layout.py`
from [zhufeng13579-lab/Pink-Gold-Christmas-Tree](https://github.com/zhufeng13579-lab/Pink-Gold-Christmas-Tree).

**Live demo: <https://cyyy-hed.github.io/christmas-tree-v17.6/>**

## What it is

`index.html` (~48 KB, no dependencies, no build step) reproduces the original scene in the browser:

- ~375,000 particles distributed over the same 22 logical blocks (gold galaxy ring, arms, ribbon,
  fine filament, dust tail, tree volume, pearls, gold flares, five-point star, snow, ground fill, star dust, sky haze)
- the same helical ribbon parametrisation, camera framing (yaw -π/2, pitch 0.43, 47° fov) and HDR pipeline
- quarter-resolution two-stage Gaussian bloom (threshold 0.57, strength 0.52), 0.90 exposure tonemap
- SDF five-point star, sprite-based bokeh snow, hand-written "Merry Christmas" caption

## Controls

| Input | Action |
| --- | --- |
| Drag | Rotate |
| Wheel | Zoom |
| Space | Toggle auto-rotation |
| `+` / `-` | Exposure |
| `[` / `]` | Bloom strength |
| `S` | Save PNG |
| `R` | Reset camera |

Portrait screens scale particle count down and pull the camera back automatically.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/index.html
```

GitHub Pages is enabled on `main` / root, so a push to `main` republishes the site.

## Differences from the Python version

Python needs `numpy`, `pygame` and `moderngl` and renders offline through a desktop GL context.
This port recreates the particle generation with a deterministic seed in JavaScript, so the
composition matches frame-for-frame, but runs at whatever your GPU can do in real time.
