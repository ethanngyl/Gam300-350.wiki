## The idea

Genesis is a web app, usable on desktop and on phones, that turns photos or a short video of a real object into a 3D model you can view, arrange into scenes and export. A desktop editor built on the same renderer lets users open, edit and export the same models offline.

## The problem

Showing a physical object to someone who is not in the room usually means a handful of flat photos. Photos hide the sides and back, cannot be turned, and do not convey size or shape well. Existing 3D scanning tools tend to need special hardware, desktop software or 3D experience, which puts them out of reach for most people.

## Who it is for

- **Small online sellers and makers** who want customers to see a product from every angle.
- **Educators and museums** who want artefacts to be inspected without handling them.
- **Hobbyists** who want real objects in a game, a scene or a 3D print.

## What Genesis does

1. **Capture:** take photos with the browser's camera, upload photos or a walkaround video, or reuse photos already in your Media Library. At least 8 photos are needed; 40-80 overlapping photos give the best results.
2. **Check:** before upload, each photo is checked for blur, poor exposure and near-duplicates. The Photo Editor can fix them, leave them out, or remove the background.
3. **Build:** the backend works out where each photo was taken (COLMAP) and trains a Gaussian splat model (Brush). Builds run in the background, so the user can keep using the app and follow progress in the build panel.
4. **View and use:** the finished model opens in the browser, drawn by our own renderer compiled to WebAssembly. It can be placed into a 3D scene with the Scene Builder, or downloaded as `.ply` or `.obj`.
5. **Desktop editor:** the same renderer in a C++ / Qt app signs in to the same account, downloads models, arranges them into scenes, crops and trims splats, and exports to `.ply`, `.obj`, `.glb` and `.stl`.

## Goals

- Anyone with a phone can make a usable 3D model of a small object without special hardware.
- Bad photos are caught before a build, not after a long wait.
- One renderer, shared by the website and the desktop editor, so a model looks the same everywhere.
- Models are stored per account and can be opened from any machine.

## Scope

**In scope:** small to medium objects that can be walked around or turned on a turntable; a website for desktop and phone; a desktop editor; per-account storage; export for other 3D tools and 3D printing.

**Out of scope:** room- or building-scale scans, real-time scanning on the phone itself, and full mesh editing.