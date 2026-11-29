# Methodology

1. **Capture:** photos (or a video) of an object are taken from many angles all the way around it, with plenty of overlap between shots.
2. **Camera positions:** COLMAP (structure from motion) works out where each photo was taken from and builds a sparse point cloud of the object.
3. **Gaussian splats:** Brush trains a Gaussian splat model on the photos and COLMAP's output. The result is a `.ply` file of splats, each with a position, size, rotation, colour and opacity, which together reproduce the object's appearance.
4. **Rendering:** our own C++ engine draws the splats directly, both in the desktop editor and in the website (the same renderer compiled to WebAssembly). For use in other tools, models can be exported as `.obj`, `.glb`, `.stl` or `.ply`.
5. **Separation of parts:** the frontend (the scanner website) and the backend (the reconstruction pipeline) were developed as separate parts from the start, and connect only through the backend's REST API. The engine is the visualiser, separate from both.
6. **Early testing:** the first scans used small objects on a spinning phone stand focused on a fixed point, like a spinning photo booth, to get consistent, well-overlapping photos for early rendering tests. The optional background removal step is designed for this kind of turntable capture.