# Methodology

## Pipeline

1. **Capture:** photos (or a video) of an object are taken from many angles all the way around it, with plenty of overlap between shots. The website needs at least 8 photos and recommends 40-80.
2. **Photo checks:** before upload, the website checks each photo for blur, poor exposure and near-duplicates, so problems are fixed before a build rather than discovered after it. Edits are applied to copies; the originals are never changed.
3. **Frames and masks:** for videos, frames are extracted first. Background removal is optional and works best for turntable captures.
4. **Camera positions:** COLMAP (structure from motion) works out where each photo was taken from and builds a sparse point cloud of the object.
5. **Gaussian splats:** Brush trains a Gaussian splat model on the photos and COLMAP's output. The result is a `.ply` file of splats, each with a position, size, rotation, colour and opacity, which together reproduce the object's appearance. The user picks the model detail (Low, Medium or High), which sets the number of training steps.
6. **Rendering:** our own C++ engine draws the splats directly, both in the desktop editor and in the website (the same renderer compiled to WebAssembly). The website exports `.ply` and `.obj`; the desktop editor also exports `.glb` and `.stl`.

## How we built it

- **Separation of parts:** the frontend (the scanner website) and the backend (the reconstruction pipeline) were developed as separate parts from the start, and connect only through the backend's versioned REST API (`/api/v1`). The engine is the visualiser, separate from both.
- **Builds as jobs:** each upload becomes a job with its progress saved to disk. Jobs wait in a queue (one build at a time per user, different users in parallel) and resume after a restart.
- **Failing early and clearly:** too few photos are refused at upload, photo problems are flagged before upload, and a failed build explains why and offers a retry.
- **Early testing:** the first scans used small objects on a spinning phone stand focused on a fixed point, like a spinning photo booth, to get consistent, well-overlapping photos for early rendering tests.
- **Measuring:** every build records how long each phase took, the training stats and the hardware. The metrics dashboard compares builds and the desktop editor's frame timings.
- **Design first:** screens are designed in Figma for desktop and phone, then built and reviewed against the designs.
- **Process:** we work in sprints tracked in Jira. Each change goes through a pull request with a review, and GitHub Actions runs tests, lint and a build on every push.