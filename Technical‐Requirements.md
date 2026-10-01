# Technical Requirements

- A frontend web/mobile application for the user, built in JS/React, standalone from the engine. It captures images of an object — ideally 30–60 images.
- **COLMAP** runs in the backend, determining camera positions and generating sparse points.
- A **Gaussian** model trains on the captured images on top of COLMAP's output, also in the backend. A `.ply` file is generated once training completes and sent to the engine.
- The **engine** loads the `.ply` file and renders/draws the object from what's in the file.
- COLMAP can fail at times due to photo quality or poor overlap between shots — a failsafe is needed for this case.
- `.ply` files and image files are stored in folders on a local system for now.
- A bridge is needed between the frontend and backend, for uploading images.
- A bridge is needed between the backend and the engine, for delivering the `.ply` file.
- The engine renders the 3D model for display in a desktop application.