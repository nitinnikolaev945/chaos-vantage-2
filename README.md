<h1 align="center">Chaos Vantage 2 - Realtime Ray Tracing Renderer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Chaos Vantage 2 - real-time ray tracing, architectural visualization, V-Ray scene import, GPU rendering</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Chaos Vantage 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Download and Install</h2>

<p align="center">
  <a href="https://nitinnikolaev945.github.io/chaos-vantage-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Chaos Vantage 2 is a real-time ray tracing renderer that turns V-Ray scenes into live, editable GPU renders.
* On day one you open a .vrscene, orbit the camera, and tweak materials while frames keep rendering.
* After you press Start, the viewport streams ray-traced frames and every edit updates instantly.

## First 3 clicks

1. Click **File > Open** and pick a `.vrscene` exported from V-Ray or a bundled sample scene.
2. Click the **Render** button in the top toolbar to start live ray tracing in the viewport.
3. Click **View > Camera > Create Camera** (or press **F12**) to add a new camera and frame your shot.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+N | New scene |
| Ctrl+O | Open scene |
| Ctrl+S | Save scene |
| Ctrl+Shift+S | Save scene as |
| F5 | Start / stop live render |
| F12 | Create new camera |
| Space | Toggle camera navigation mode |
| W | Toggle wireframe overlay |
| Ctrl+R | Reset camera view |
| F11 | Toggle fullscreen viewport |

## Next steps

* **Export from V-Ray** - Learn the `.vrscene` export settings in 3ds Max or V-Ray for the cleanest import.
* **Lighting pass** - Swap the HDRI environment and tune sun/sky values to match your reference shot.
* **Animation preview** - Set camera keyframes on the timeline and scrub to check motion in real time.

## FAQ

### Does Chaos Vantage 2 open native .max or .blend files directly?
No, it consumes `.vrscene` files. Export from your DCC tool with the V-Ray exporter, then open the file in Vantage.

### Can I edit materials while the render is running?
Yes. Material, light, and camera changes apply live in the viewport without restarting the renderer.

### Why is my scene dark after import?
Check that lights were included in the export and that exposure in the Vantage camera settings matches your DCC scene.
​
## Notes

Chaos Vantage is a trademark of Chaos Software. Windows is a trademark of Microsoft Corporation. This page is an unofficial quick-start reference and is not affiliated with or endorsed by Chaos.

<!-- m:cd3e477e0f -->

