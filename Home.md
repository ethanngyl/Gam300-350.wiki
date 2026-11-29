# Genesis - CoDe-Fine

Genesis turns photos or a short video of a real object into a 3D model you can view, arrange into scenes and export. It runs in the browser on desktop and phones, with a desktop editor built on the same renderer.

## How it works

1. **Capture:** take photos with the browser's camera, upload photos or a walkaround video, or reuse photos from your Media Library.
2. **Check:** photos are checked for blur, poor exposure and near-duplicates before upload, and can be fixed in the Photo Editor.
3. **Build:** the backend runs COLMAP to find the camera positions, then trains a Gaussian splat model with Brush. Builds run in the background.
4. **Use:** view the model in the browser, place it in the Scene Builder, or export it as `.ply` or `.obj`. The desktop editor also exports `.glb` and `.stl`.

## Repository layout

| Folder | What it holds |
|---|---|
| `packages/src/web-app` | The website (React + Vite) |
| `packages/src/backend` | REST API, accounts, build queue and reconstruction pipeline (Node.js / Express) |
| `packages/src/metrics-dashboard` | Build and performance metrics dashboard |
| `packages/src/audio` | UI sounds and the audio helper |
| `engine` | Desktop editor and splat renderer (C++20 / Qt / OpenGL), plus its WebAssembly build for the website |
| `tools` | Python scripts used by the pipeline (frame extraction, background removal, recentring) |
| `docs` | Detailed architecture and API documentation |

## Wiki contents

- [Project Proposal](Project-Proposal): the problem, who Genesis is for, goals and scope
- [Team](Team): members, roles and how we work
- [Methodology](Methodology): the reconstruction pipeline and how we built it
- [Technical Requirements](Technical-Requirements): what each part of the system must do
- [Architecture](Architecture): how data flows between the website, backend, VM and engine
- [Dependencies](Dependencies): every library and tool we use, and why
- [Use Cases](Use-Cases): who uses Genesis and the main things they do
- [Demo Concept](Demo-Concept): what we show and how