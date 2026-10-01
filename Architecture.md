# Architecture

High-level flow of data through the system:

1. **Frontend (web/React)** — captures 30–60 photos of an object via the browser's camera, drag-and-drop, or file upload. Sends the photo batch to the backend.
2. **Backend** — runs COLMAP on the photo batch to recover camera poses and a sparse point cloud, then trains a Gaussian Splat model on top of that output. Produces a `.ply` file once training finishes.
3. **Engine** — loads the `.ply` file and renders the reconstructed object.

The frontend and backend are developed as independent, standalone pieces connected by an upload bridge; the backend and engine are connected by a second bridge that delivers the finished `.ply`.

*(Expand this page with an actual diagram and more detail as the architecture firms up — this is a starting skeleton based on the PDD.)*