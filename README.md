# Graphlair Motion Studio

A mobile-responsive, browser-based 3D product mockup and motion editor.

## Studio

When GitHub Pages is enabled, the website will be available at:

**https://nafis-tamim.github.io/3d/**

## Available features

- 12 categories: T-shirt, jersey, hoodie, pant, cap, mug, bottle, banner, billboard, package box, tote bag, and 3D logo.
- Interactive 3D orbit and camera zoom.
- Upload a PNG, JPEG, WEBP, or SVG design, select a product color, position and scale the artwork.
- Change backdrop and studio light.
- Animations: turntable, float, stylized running/walking, reveal, still.
- Download a PNG (including optional transparent background).
- Record WebM videos in supported browsers and download scene settings as JSON.
- Responsive mobile and desktop design.

## Run locally

Open using a local HTTP server, for example:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000/ .

Three.js is loaded using esm.sh and requires a network connection.

## Deploy with GitHub Pages

1. Open repository **Settings → Pages**.
2. Select **GitHub Actions** as the build and deployment source.
3. Run the `Deploy Graphlair Motion Studio` workflow or push a new commit to `main`.
4. When the workflow succeeds, visit https://nafis-tamim.github.io/3d/ .

## Technical limitations

This is a functional browser-based 3D prototype; garment geometries are simplified. Running and walking are stylized motions, **not** photorealistic human animation. True cloth physics, rigged human models, real-world fabric scans, MP4/4K renders and high-end ray-traced product films need quality 3D assets and a Blender/GPU rendering backend.

Saved project JSON contains settings only and does not embed uploaded artwork.
