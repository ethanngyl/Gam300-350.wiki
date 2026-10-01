# Methodology

- Take photos of an object from various angles, then run a Gaussian Splatting via COLMAP pipeline to produce point clouds.
- The point clouds are run through a custom 3D engine to render them into 3D objects (`.obj`, `.glb`, etc.).
- The frontend is the scanner; the backend is the visualizer pipeline.
- Frontend and backend are split from the start of development.
- Initial frontend testing scans small objects via a spinning phone stand focused on a fixed point (similar to a spinning photo booth), to get accurate point clouds for early rendering tests.