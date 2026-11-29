Genesis has four parts. A **website** where users take or upload photos and view their 3D models. A **backend** that stores accounts and runs builds. A **reconstruction pipeline** that turns photos into a Gaussian splat model. And the **Codefine engine**, a C++ splat renderer used by both the desktop editor and the website.

For every package and its licence, see [[Dependencies]]. For how the parts connect, see [[Architecture]].

## At a glance

| Layer | Main technologies |
|---|---|
| Website | React 19, Vite 8, JavaScript (ES modules), CSS |
| 3D in the browser | Codefine engine compiled to WebAssembly (WebGL 2), with `@mkkellogg/gaussian-splats-3d` / three.js as the fallback |
| Backend | Node.js 22+, Express 5 |
| Database | SQLite, through Node's built-in `node:sqlite` |
| Reconstruction | COLMAP (camera poses), Brush (Gaussian splat training), Python 3.12 scripts |
| Desktop editor | C++20, Qt 6.8, OpenGL, Dear ImGui |
| Testing | `node:test`, load / stress / soak scripts, a performance-budget script, an in-engine stress test |
| Code quality | ESLint, Ruff, clang-tidy |
| CI / deployment | GitHub Actions on a self-hosted runner, PM2 on the VM |

## Website (frontend)

- **React 19:** builds the screens (landing, sign-in, home, camera, media library, model page, scene builder, settings).
- **Vite 8:** dev server and production build (`npm run dev`, `npm run build`).
- **Plain CSS with theme variables** (`--forma-*`): light and dark themes, plus layouts for phones (760 px and below).
- **Browser APIs:** `getUserMedia` for the in-app camera, `navigator.onLine` for the offline notice, `localStorage` for per-browser preferences.
- **3D viewing:**
  - `@codefine/splat-renderer`: our own engine renderer compiled to WebAssembly. This is the default viewer.
  - `@mkkellogg/gaussian-splats-3d` with three.js: a fallback splat viewer the user can switch to.
  - three.js: shows `.obj` models and powers the scene builder viewport.

## Backend (API server)

- **Node.js 22.13+ and Express 5:** the REST API (`/api/v1/...`), described in an OpenAPI file.
- **SQLite (`node:sqlite`):** stores users, sessions, jobs and the shared media library. It needs no separate database server.
- **multer and file-type:** handle photo and video uploads, and check each file's real type from its contents, not its name.
- **ajv:** validates request bodies against JSON schemas.
- **nodemailer:** sends password-reset emails.
- **Authentication:**
  - email and password, stored only as salted **scrypt** hashes
  - **Google OAuth 2.0** sign-in
  - session cookies.
  - `AUTH_MODE` selects `local` (standalone), `authority` (the VM) or `client` (a team machine that signs in through the VM).
- **Job queue:** builds are queued per user and run as child processes. Rate limits protect the API, builds and downloads.

## Reconstruction pipeline

Each build runs these steps in order, and progress is written to `status.json`:

1. **Frame extraction** (`extract_frames.py`, OpenCV): only for video uploads, picks frames from the video.
2. **Background removal** (`make_masks.py`, rembg + ONNX Runtime): optional, masks out the background. Uses the GPU on NVIDIA machines.
3. **COLMAP:** finds matching features and works out where each photo was taken (CUDA build when available).
4. **Brush:** trains the Gaussian splat model from the photos and camera poses.
5. **Post-processing** (`normalize_ply.py`, `auto_crop.py`): centres, orients and crops the result into the final `.ply`.

`tools/get-tools.ps1` downloads COLMAP and Brush, so every machine uses the same versions.

## Codefine engine

- **C++20, built with CMake.** Libraries are fetched automatically with `FetchContent`.
- **Desktop editor:** opens, edits and exports splat models, and can generate models locally with the same COLMAP and Brush tools.
  - **Qt 6.8** (Widgets, OpenGL, Network) for the window, the menus and talking to the backend.
  - **OpenGL** with **GLEW**.
  - **Dear ImGui (docking)** and **ImGuizmo** for the editor panels and the move / rotate / scale gizmo.
  - **GLM** for maths, **happly** to read `.ply` files, **stb** for images, **FreeType** for text.
- **Web build:** **Emscripten** compiles the same renderer code (`SplatLoader`, `SplatRenderer`, `Shader`, `Camera`) to **WebAssembly + WebGL 2**. It is packaged as `@codefine/splat-renderer` (`engine/build-web.bat`). The website and the editor therefore draw splats with the same code.
- **Packaging:** CPack produces a zip, plus an NSIS installer when NSIS is installed. The package includes the Qt runtime, sample models, COLMAP and Brush.

## Testing and code quality

- **`node:test`:** backend unit and integration tests (`npm test`). Each test starts its own temporary server and database.
- **Performance and load scripts:**
  - `npm run perf`: checks response times against set budgets.
  - `npm run load`: load test.
  - `npm run stress:ramp`, `stress:heavy`, `stress:soak`: stress tests.
- **Engine:** a built-in stress test and frame metrics (FPS, 1% lows), shown on the metrics dashboard (React + Vite, `npm run metrics:start`).
- **Linters:**
  - ESLint 10 (with React Hooks rules) for JavaScript.
  - Ruff for the Python scripts.
  - clang-tidy for the C++ engine (`engine/lint-cpp.sh`).
- **swagger-parser:** checks that the OpenAPI description is valid.

See [[Testing and Results]] for what each test covers and the latest results.

## Build, CI and deployment

- **GitHub Actions, self-hosted runner:**
  - `ci.yml` runs on every push: install, tests, ESLint and website build, Ruff, clang-tidy.
  - `deploy.yml` is started by hand. It pulls the code, builds the website and restarts the server with **PM2**.
- **Start scripts:**
  - `run-all.bat`, `packages/start.bat`, `start-linux.sh`: install what's missing (Node packages, the Python packages, COLMAP / Brush) and start the server.
- **Configuration:** a `.env` file in `packages/src/backend` (see `.env.example`). Secrets are never committed.

## Why this stack

- **Same renderer everywhere:** compiling the C++ engine to WebAssembly means the website and the desktop editor show the same result, and a renderer fix only has to be made once.
- **Few moving parts:** Express and the built-in SQLite run from one `npm install`, with no separate database server, so any team machine or the VM can run the whole backend.
- **Proven reconstruction tools:** COLMAP is the standard tool for working out camera poses, and Brush trains splats on any modern GPU (not only NVIDIA). The Python scripts around them stay small and easy to replace.
- **Lint and tests in CI:** every push is tested and linted in all three languages, so a broken change is caught before it reaches the VM.