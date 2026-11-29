How we check that the project works, how fast it is, and how it holds up under load. It covers what each check does, which part of the project it covers, why we have it, how to run it, and the latest results.

| Check | Covers | When it runs | Command |
|---|---|---|---|
| Backend tests | Backend API, accounts, queue, data | Every push (CI) | `npm test` |
| JavaScript lint | Website + backend code | Every push (CI) | `npm run lint` |
| Website build | Website (React) | Every push (CI) | `npm run build` |
| Python lint | Reconstruction tools (`tools/*.py`) | Every push (CI) | `ruff check --config ruff.toml tools` |
| C++ lint | Engine renderer (`engine/src/gfx`, `src/splat`) | Every push (CI) | `bash engine/lint-cpp.sh` |
| Performance budget | API speed per route | On demand | `npm run perf` |
| Load test | Many users at once | On demand | `npm run load` |
| Stress tests | Breaking point, heavy work, long runs | On demand | `npm run stress:ramp` / `stress:heavy` / `stress:soak` |
| Engine stress tests | Desktop editor with very large scenes | On demand | Stress Test panel in the editor |
| Metrics | Builds, live API speed, page loads, engine frame times | Always recorded | Metrics dashboard |

All `npm` commands run in `packages/`.

---

## GitHub Actions (CI)

**File:** `.github/workflows/ci.yml`. **Runs on:** every push and every pull request, on our self-hosted runner. **Why:** a broken change is caught before it's merged or deployed, not by a user. Every step is **blocking**: if any check fails, the run fails and the commit shows a red ✗.

There are three jobs, which run in parallel:

### 1. `build` (Node.js 22)
1. `npm ci`: installs the exact versions in `package-lock.json`, so CI tests what we ship.
2. **Backend tests** (`npm test`): see [Backend tests](#backend-tests-npm-test).
3. **Lint** (`npm run lint`): ESLint on all website and backend JavaScript.
4. **Website build** (`npm run build`): Vite builds the React website. This catches broken imports, syntax errors and bad file encodings before they reach the server.

### 2. `python-checks`
- **What:** [Ruff](https://docs.astral.sh/ruff/) (pinned to 0.16.10) lints the reconstruction tools in `tools/` (frame extraction, background removal, covers, thumbnails, normalising), using `ruff.toml`.
- **Rules:** Pyflakes errors, pycodestyle, import order, Python upgrades and common bug patterns (`E`, `F`, `W`, `I`, `UP`, `B`), for Python 3.10.
- **Why:** these scripts run inside the build pipeline, and a mistake there only shows up as a failed build much later.

### 3. `cpp-lint`
- **What:** clang-tidy (pinned to 22.1.8) checks the engine's renderer code (`engine/src/gfx`, `engine/src/splat`) with the checks in `engine/.clang-tidy`, via `engine/lint-cpp.sh`.
- **Why that part:** the renderer is shared by the desktop editor and the website (WebAssembly), and it doesn't need Qt, so it can be checked on any machine.

### Deploy (manual)
`.github/workflows/deploy.yml` isn't a test. It's run by hand from the Actions tab, and updates the VM to the chosen branch: `git checkout`, `npm ci`, website build, `pm2 restart`. Deploy only a commit whose CI run is green.

**When CI fails:** open the run in the Actions tab, click the red job, and read the failing step's log. Run the same command locally (e.g. `npm test`) to reproduce it.

---

## Backend tests (`npm test`)

**What:** 134 automated tests in `packages/src/backend/tests/`, run with Node's built-in test runner (`node:test`).

**How they work:** each test file starts the **real** backend (`server.js`) on its own temporary folder, with no `.env` (`tests/helpers.js`), then sends real HTTP requests. So the tests never touch `data/app.db`, `jobs/` or anyone's settings, and need no COLMAP or GPU. Files run one at a time, and every test has a time limit, so a freeze fails instead of hanging.

| File | Tests | What it checks |
|---|---|---|
| `auth.test.js` | 14 | Sign-up and sign-in; every protected route refuses a request without a session; passwords and session tokens are stored only as hashes; sign-out; admin-only routes; the VM's machine-to-machine key; login limits. |
| `google.test.js` | 12 | Google sign-in against a fake Google server, including team machines signing in through the VM with one-time codes. |
| `password-reset.test.js` | 12 | "Forgot password?" with an emailed 6-digit code: the full reset, wrong and expired codes, the resend cooldown, weak passwords, codes stored as hashes, team machines going through the VM. |
| `queue.test.js` | 8 | The build queue: one build at a time per user and different users in parallel, the optional machine limit, place-in-line messages, cancelling while waiting, and resuming waiting builds after a restart. |
| `ratelimit.test.js` | 12 | Rate limits: the general API limit, builds per user, model downloads; admins exempt; the wait messages. |
| `concurrency.test.js` | 4 | Many users at once: 30 users run a whole visit at the same time; 25 simultaneous edits of one scene don't deadlock; 8 uploads and 4 rejected uploads while 10 users browse; the server still answers quickly afterwards. |
| `scenes.test.js` | 11 | Saved scenes: save → load gives back exactly what was saved (also after a restart); old formats converted; invalid or newer scenes refused; users only see their own. |
| `openapi.test.js` | 12 | `openapi.yaml` is valid, lists exactly the server's routes, has examples for every operation, and the real server's replies match it. |
| `versions.test.js` | 11 | API versions: `/api/v1` behaviour, old unversioned paths still work but are marked deprecated, unknown versions return 404, a broken catalog stops startup. |
| `adapters.test.js` | 12 | Data from the VM is checked and converted; `JOB_SOURCES` switches where jobs come from; old `status.json` records are converted or refused. |
| `migrations.test.js` | 5 | Database migrations: a clean database, an old one, running twice, a database newer than the code, a failing migration rolling back. |
| `thumbnails.test.js` | 8 | Small photo previews: made and cached, shared between requests, other users' photos hidden, a fallback when no preview can be made. |
| `performance.test.js` | 9 | The live performance measurements: percentile maths, per-route counts, page-load reports, who can read them, keeping and deleting old data. |
| `secrets.test.js` | 4 | No secrets in the repository: no key-shaped values in tracked files, `.env` files ignored by Git, and no server-only secret mentioned in the website code. |

**Latest result:** 134 passed, 0 failed (2026-11-28).

---

## Lint and build (`npm run lint`, `npm run build`)

- **ESLint** (`eslint.config.js`): the recommended JavaScript rules plus the React hooks rules (e.g. missing effect dependencies) and React fast-refresh rules, with browser and Node globals. **Why:** it catches bugs such as unused variables, wrong hook use and undefined names before runtime.
- **Vite build:** builds the website for production into `web-app/dist/`, which the backend serves. **Why:** if the website doesn't build, it can't be deployed.

---

## Performance budget (`npm run perf`)

**What:** measures each main API route one request at a time, after a warm-up, and prints p50 / p95 / max against the budget. It exits with an error if any route is over budget. **Covers:** API speed on the machine running the backend. **Script:** `packages/src/backend/perf-budget.js`.

| Area | Budget (p95) | Latest (2026-11-07, local) |
|---|---|---|
| API JSON routes (catalog, jobs, scenes, …) | ≤ 200 ms | 1.0–11.1 ms |
| Sign-in (password hashing is slow on purpose) | ≤ 500 ms | 52 ms |
| Largest model download (fox, ~72 MB) | ≤ 3 s | 267 ms |
| Website first contentful paint (deployed VM) | ≤ 1.8 s | 1.8s |
| Website fully loaded (deployed VM) | ≤ 3 s | 2.5 s |
| Engine desktop editor, fox.ply (304,526 splats) | 60 FPS | 130–160 FPS |
| Web viewer, desktop / phone | 60 / 30 FPS | 60–140 / 87–90 FPS |

The FPS numbers are measured by hand: the editor's FPS readout or Record Metrics, and Chrome's Frame Rendering Stats for the web viewer. See the README's "Performance budget" section for the method.

---

## Load test (`npm run load`)

**What:** `LOAD_USERS` users (default 100) each run a whole visit at the same moment, `LOAD_ROUNDS` times (default 3). A visit is: sign up, catalog, jobs, create / edit / delete a scene, feedback, sign out (`tests/simulatedUser.js`). It prints totals, requests per second and p50 / p95 per route. It fails on any failed request, any 5xx, or a server that stops answering.

**Latest (2026-11-08):** 3,600 requests, **0 failed, 0 server errors**, about 690 requests/s. Light routes stay at p95 45–240 ms.

**Finding and fix:** sign-ups queued behind Node's 4 worker threads (password hashing). Setting `UV_THREADPOOL_SIZE=16` cut sign-up p95 from 858 to 470 ms and raised throughput by 31%. It's now set on the VM and in the Docker image.

---

## Stress tests (`npm run stress:ramp | stress:heavy | stress:soak`)

**What:** they push the backend past normal use (`packages/src/backend/stress-test.js`). Each one starts the real backend on temporary data with the real rate limits and `UV_THREADPOOL_SIZE=16`. Each simulated user is a new account from a made-up IP address (`TRUST_PROXY=true` with `X-Forwarded-For`), so the per-address limits are spread across them. They aren't in CI, because they take minutes.

- **Ramp: where does it break?** It runs 50 → 100 → 200 → 400 → 800 users at once, one visit each, until a request fails or p95 passes 1 s.
  - **Latest (2026-11-24):** within the 200 ms budget up to 100 users at once, under 1 s up to 400, and still working at 800, with 0 failures.
- **Heavy: do builds and downloads slow everyone down?** 20 users browse while 20 full model downloads, 10 uploads of 50 photos, 5 rejected uploads and 50 sign-ins all start at once. It checks every answer is right, every download is complete, and the build queue empties.
  - **Latest:** browsing p95 went from 20 to 89 ms; each download completed (about 7 s); sign-in p95 was 337 ms.
- **Soak: does memory or speed drift over time?** 10 users browse continuously for 30 minutes. Each minute it records memory, requests, p95 and failures. It fails if memory at the end is over 1.5× its size after warm-up, or if any request fails.
  - **Latest (60 minutes):** process memory 88 → 119 MB, back to 89 MB after Node's cleanup at minute 37, 0 failures, about 207,000 requests.

---

## Engine stress tests (desktop editor)

**What:** the editor's **Stress Test** panel (`engine/src/Manager/StressTestRunner.cpp`) runs timed tests on the open scene, such as generating and loading very large splat models and moving or editing many splats at once. Each step's time appears as a row, and failed steps are shown in red. **Why:** it shows how the editor copes with scenes much bigger than a normal scan, and which step slows down first.

---

## Metrics (always recorded)

| What | Where it comes from | Where to see it |
|---|---|---|
| **Every build:** time per phase (masking, COLMAP, training, …), training speed, splat count, file size, GPU memory and use, hardware | `backend/metrics.js` → `jobs/metrics.jsonl` and each job's `metrics.json` | Metrics dashboard (`npm run metrics:start`, or `packages/start-metrics.bat`) |
| **Live API speed and page loads:** p50 / p95 / p99 per route, and website load times reported by browsers | `services/performance.js`, `pageLoadTiming.js` | `GET /api/v1/metrics/performance` (admins) |
| **Engine frame times:** per-frame CPU and GPU time, dropped frames | View → Record Metrics (Ctrl+Shift+R) in the editor → `FrameMetrics.cpp` | Metrics dashboard, Engine tab |

**Why:** builds take minutes and depend on the hardware, so these records let us compare runs across machines and settings, and spot slow phases or regressions.

---

## Running everything locally

In `packages/`:

    npm ci
    npm test
    npm run lint
    npm run build
    npm run perf                    # optional
    npm run load                    # optional
    npm run stress:ramp             # optional; also stress:heavy, stress:soak

On Windows PowerShell, use `npm.cmd` if `npm` is blocked by the execution policy.