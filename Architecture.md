# Architecture

High-level flow of data through the system:

**1. Website (React, packages/src/web-app)**: The user takes photos with the browser's camera, uploads photos or videos, or picks photos from their Media Library. The Photo Editor flags blurry, dark or near-duplicate photos before upload (40–80 overlapping photos are recommended). The files are sent to the backend's REST API (/api/v1/upload). Builds then run in the background: a build panel shows each one's progress, and leaving the page doesn't stop it.

**2. Backend (Node.js / Express, packages/src/backend)**: It handles accounts and sessions (SQLite), rate limits and the REST API. Each upload becomes a job. Jobs wait in a build queue: each user runs one build at a time, while different users' builds run side by side. The reconstruction pipeline (pipeline.js) then runs these steps:
    - extracts frames from videos (extract_frames.py).
    - optionally removes backgrounds (make_masks.py).
    - runs COLMAP to recover camera poses and a sparse point cloud.
    - trains a Gaussian splat model with Brush.
    - recenters the result (normalize_ply.py, optionally auto-cropped).
Each job's progress is saved to its status.json, so waiting builds resume after a restart. The finished .ply is served through the API.

**3. Shared library (the VM)**: Each team machine sends its finished jobs (photos and .ply) to the VM. Every machine's Media Library then lists the user's models from there, so a model built on one machine is visible from any other.

**4. Engine (C++20 / Qt / OpenGL, engine)**: One splat renderer (SplatRenderer.cpp) is used in two places:
    **- Desktop Editor**: opens .ply files, arranges models into scenes, and exports them. It signs in with the same accounts and downloads models through the backend API. It can also build models on the same PC with the same tools, without the server.
    **- Website Viewer**: the same renderer, compiled to WebAssembly (@codefine/splat-renderer), draws models in the browser on the model page and in the Scene Builder.

**5. Metrics**: The pipeline records how long each phase took, the training stats and the hardware for every build (metrics.jsonl). The desktop editor can record per-frame performance. The metrics dashboard (packages/src/metrics-dashboard) shows both.

**6. How The Pieces Connect**: The website, the desktop editor and the VM all talk to the backend over the same REST API (/api/v1). The finished .ply reaches them in three ways:
    - the website and the editor download it from the API.
    - the backend copies it into the engine's samples folder.
    - it's sent to the VM's shared library.

![Architecture](https://github.com/user-attachments/assets/a087a9cc-19ff-4edc-b85b-35eab882c291)
