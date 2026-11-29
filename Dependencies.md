# Dependencies

This page lists every library and tool the project depends on: what it does, why we chose it, how we use it, and which files use it. The npm packages are declared in [`packages/package.json`](../blob/main/packages/package.json) and locked in `packages/package-lock.json` (install with `npm ci` in `packages/`).

We keep the number of dependencies small on purpose. Where Node.js has something built in, we use that instead (see [Built into Node.js](#built-into-nodejs-no-package-needed)).

---

## Runtime dependencies (npm)

These are installed on every machine that runs the website or the backend.

### express (^5.2.1): web server and REST API
- **What it does:** a minimal web framework for Node.js: routing, middleware, and JSON request/response handling.
- **Why we use it:** it's the standard choice for a Node REST API, with a small, well-known API surface. Express 5 also passes errors from async route handlers to the error middleware automatically.
- **How we use it:** `server.js` creates the app, mounts the `/api/v1` routers, serves the built website, and installs the JSON error handler. Each file in `routes/` is an `express.Router()`.
- **Files:** `backend/server.js`, `backend/routes/*.js` (account, auth, catalog, docs, feedback, jobs, libraryStore, metrics, passwordReset, sampleJobs, scenes), `metrics-dashboard/server.js`.

### multer (^2.3.0): photo and video uploads
- **What it does:** parses `multipart/form-data` requests and saves the uploaded files to disk.
- **Why we use it:** Express doesn't handle file uploads itself. multer streams files straight to disk instead of holding them in memory, and enforces file-size and file-count limits.
- **How we use it:** photos are saved into the job's `images/` folder with stable names (`0000.jpg`, `0001.jpg`, …), with limits of 400 files and 30 MB each. Videos and GIFs use a separate configuration. Its errors, such as a file being too large, are turned into clear 400/413 replies.
- **Files:** `backend/middleware/uploads.js`, `backend/middleware/errors.js`.

### file-type (^22.1.0): checking what a file really is
- **What it does:** detects a file's real type from its first bytes (its "magic number"), not from its name.
- **Why we use it:** a file's name and the type the browser reports can't be trusted. Checking the content stops non-images being uploaded as photos, and lets us rename a real JPEG that was sent as `photo.heic`.
- **How we use it:** after multer saves an upload, each file is checked. Anything that isn't a real JPEG/PNG (photos), or a video/GIF (the Video Extractor), is rejected, and wrongly named files are renamed to match their content.
- **Files:** `backend/middleware/uploads.js`, `backend/routes/account.js` (profile pictures), `backend/routes/libraryStore.js` (files received by the VM).

### ajv (8.17.1): JSON Schema validation
- **What it does:** validates JSON data against JSON Schema documents.
- **Why we use it:** our data formats (saved scenes, job status files, the catalog, API replies) are written down as schemas in `backend/schemas/`. Ajv checks data against them, so bad data is refused with a clear message instead of breaking something later.
- **How we use it:** `schemas.js` compiles each schema once and exposes `validate(name, data)`. It checks scenes before saving, `status.json` files when they're read back, and the catalog at startup. The tests use Ajv's 2020-12 version to check that API replies match `openapi.yaml`.
- **Files:** `backend/schemas.js`, `backend/tests/openapi.test.js`, `backend/tests/adapters.test.js`.

### nodemailer (10.2.1): password reset emails
- **What it does:** sends email over SMTP.
- **Why we use it:** password reset sends a one-time code by email. nodemailer is the standard Node mail library and works with any SMTP account, such as Gmail with an app password.
- **How we use it:** `services/mail.js` builds a plain-text email (no links, images or tracking) and sends it with the SMTP settings from `.env`. Only the VM (or a machine in local mode) sends email, team machines ask the VM. In development, emails can be written to a folder instead (`MAIL_OUTBOX_DIR`).
- **Files:** `backend/services/mail.js`.

### react / react-dom (^19.2.8): the website's user interface
- **What it does:** React builds the interface from components, react-dom renders them in the browser.
- **Why we use it:** the project brief specifies a JavaScript/React frontend. Components keep each screen (Capture, Photo Editor, Media Library, Scene Builder, …) self-contained.
- **How we use it:** `main.jsx` renders `<App />` into the page. Every screen is a function component using hooks (`useState`, `useEffect`, …). `react-dom`'s `createPortal` draws dialogs and menus above the rest of the page.
- **Files:** about 50 files in `web-app/` (e.g. `main.jsx`, `App.jsx`, every `*Screen.jsx`), plus `metrics-dashboard/web/`. `createPortal` is used in `ActionDialog.jsx`, `ChangePasswordDialog.jsx`, `ContextMenu.jsx` and `ExportObjDialog.jsx`.

### @codefine/splat-renderer (local package, `file:../engine/web/package`): our engine in the browser
- **What it does:** our own C++ splat renderer (`engine/src/splat`), compiled to WebAssembly with Emscripten, with a small JavaScript API (`createSplatRenderer`, `loadPly`, …).
- **Why we use it:** the website draws models with the same renderer as the desktop editor, so a model looks the same in both, and engine fixes reach both.
- **How we use it:** it's the default viewer on the model page. `EngineSplatViewer.jsx` downloads the `.ply` in chunks, copies them straight into WebAssembly memory, and renders on demand. The compiled files (`dist/`) aren't committed: run `engine/build-web.bat` (or `build-web.sh`) to build them.
- **Files:** `web-app/EngineSplatViewer.jsx`, `web-app/codefineEngine.js`. Source: `engine/web/WebMain.cpp`, `engine/web/package/index.js`.

### @mkkellogg/gaussian-splats-3d (^0.4.7): fallback and Scene Builder viewer
- **What it does:** an open-source Gaussian splat viewer for three.js (WebGL rendering, depth sorting, orbit controls).
- **Why we use it:** it was the website's first splat viewer, before our engine was compiled to WebAssembly. It's kept as a fallback when the engine can't start (e.g. no WebGL2), and for the Scene Builder, which shows several models at once with move/rotate/scale tools.
- **How we use it:** `SplatViewer.jsx` uses it only when the engine viewer is unavailable. `SceneViewport.jsx` loads every model in the scene into one viewer, each with its own transform.
- **Files:** `web-app/SplatViewer.jsx`, `web-app/SceneViewport.jsx`.

### three (^0.186.0): 3D helpers for the website
- **What it does:** the three.js 3D library.
- **Why we use it:** gaussian-splats-3d is built on it, and it gives us ready-made controls and a mesh viewer.
- **How we use it:** `ObjViewer.jsx` previews exported `.obj` files with `OrbitControls`. `SceneViewport.jsx` uses `TransformControls` for the move/rotate/scale gizmo in the Scene Builder.
- **Files:** `web-app/ObjViewer.jsx`, `web-app/SceneViewport.jsx`.

---

## Development dependencies (npm)

These are needed only to build, lint and test, they're not part of the running server.

| Package | What it does | How / where we use it |
|---|---|---|
| **vite** (^8.3.0) | Dev server and production bundler | `npm run dev` (live reload) and `npm run build` (writes `web-app/dist/`, served by the backend). Configs: `vite.config.js` (website), `vite.metrics.config.js` (metrics dashboard). |
| **@vitejs/plugin-react** (^6.1.1) | React support for Vite (JSX, fast refresh) | Loaded in both Vite configs. |
| **eslint** (^10.10.0) + **@eslint/js** (^10.0.1) | JavaScript linter and its recommended rules | `npm run lint`, blocking in CI. Config: `eslint.config.js`. |
| **eslint-plugin-react-hooks** (^7.1.1) | Checks the rules of React hooks (e.g. missing effect dependencies) | `eslint.config.js` |
| **eslint-plugin-react-refresh** (^0.5.6) | Warns when a file breaks Vite's fast refresh | `eslint.config.js` |
| **globals** (^17.12.0) | Lists of global names (browser, Node) for ESLint | `eslint.config.js`, so `window` / `process` aren't flagged as undefined. |
| **@apidevtools/swagger-parser** (10.1.1) | Reads and validates OpenAPI documents | Backend tests load `backend/openapi.yaml`, check it's valid, and check that real replies match it (`tests/openapi.test.js`, `auth.test.js`, `adapters.test.js`). |
| **@types/react**, **@types/react-dom** (^19.2) | Type definitions for React | Editor autocomplete and hints only, the project isn't written in TypeScript. |

---

## Built into Node.js (no package needed)

The backend needs **Node.js 22.13 or newer** for these.

| Module | What we use it for |
|---|---|
| `node:sqlite` | The database (accounts, sessions, job ownership, scenes, feedback): `backend/db.js`, migrations in `backend/migrations/`. No separate database server needed. |
| `node:crypto` | Password hashing (scrypt), session tokens and reset codes. |
| `node:test` | The backend test runner (`npm test`, `backend/tests/*.test.js`). |
| `node:child_process` | Running COLMAP, Brush and the Python tools from the pipeline (`backend/pipeline.js`). |
| `fetch` / `WebSocket` | Requests to the VM, and reading the server's memory in the soak stress test. |

---

## Python packages (`tools/requirements.txt`)

Used by the pipeline's helper scripts. `start.bat` / `start.sh` install them automatically. **Python 3.10–3.13** is needed, because `rembg` doesn't support newer versions yet.

| Package | Used by | What for |
|---|---|---|
| **opencv-python** | `tools/extract_frames.py` | Pulling sharp frames out of uploaded videos. |
| **rembg** + **onnxruntime** (`onnxruntime-gpu` on NVIDIA) | `tools/make_masks.py` | Optional background removal: one foreground mask per photo, used by COLMAP and Brush. |
| **pillow** | `make_masks.py`, `make_cover.py`, `make_thumbs.py` | Image handling: masks, cut-out cover images, small preview copies. |

---

## External tools

| Tool | What for |
|---|---|
| **COLMAP** | Structure from motion: camera positions and a sparse point cloud. Downloaded into `tools/colmap` by `tools/get-tools.ps1` / `get-tools.sh`. |
| **Brush** | Trains the Gaussian splat model. Downloaded into `tools/brush`. |
| **cloudflared** | Cloudflare tunnel for reaching a team machine from outside. |
| **Caddy** + **pm2** (VM) | Caddy provides HTTPS in front of the backend, pm2 keeps the backend running and restarts it. |

---

## Engine (C++) libraries

Fetched by CMake (`engine/cmake/ImportDependencies.cmake`), so nothing needs installing by hand except Qt (installed by the engine's setup).

| Library | What for |
|---|---|
| **Qt 6** (Core, Gui, Widgets, OpenGL, Network) | The desktop editor's windows, menus and OpenGL view, and talking to the backend (`net/BackendClient.cpp`). |
| **glm** | Vector and matrix maths. |
| **GLEW** | Loading OpenGL functions. |
| **Dear ImGui** + **ImGuizmo** | In-viewport tools and the move/rotate/scale gizmo (`ui/ImGuiQtBackend.cpp`, `ui/Viewport.cpp`). |
| **happly** | Reading and writing `.ply` files (`splat/SplatLoader.cpp`). |
| **Emscripten** (web build only) | Compiling the renderer to WebAssembly for `@codefine/splat-renderer` (`engine/build-web.bat`). |

---

## Adding or upgrading a dependency
1. Run `npm install <package>` in `packages/` (add `--save-dev` for build/test-only tools) and commit **both** `package.json` and `package-lock.json`.
2. Add it to this page: what it does, why it's needed, how and where it's used.
3. Run `npm test`, `npm run lint` and `npm run build` before pushing, CI runs them too.