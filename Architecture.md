# Architecture

High-level flow of data through the system:

1. **Frontend (web/React)** — captures 30–60 photos of an object via the browser's camera, drag-and-drop, or file upload. Sends the photo batch to the backend.
2. **Backend** — runs COLMAP on the photo batch to recover camera poses and a sparse point cloud, then trains a Gaussian Splat model on top of that output. Produces a `.ply` file once training finishes.
3. **Engine** — loads the `.ply` file and renders the reconstructed object.

The frontend and backend are developed as independent, standalone pieces connected by an upload bridge; the backend and engine are connected by a second bridge that delivers the finished `.ply`.

![Architecture](https://github.com/user-attachments/assets/de122078-8b6d-49dc-88b6-55f63661089b)
![Architecture](https://github.com/user-attachments/assets/b28f01a5-c057-4a72-aee6-bb735454c9d3)
