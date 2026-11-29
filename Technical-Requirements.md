# Technical Requirements

### Capture (website)

1. A web and mobile website, built in JavaScript/React and separate from the engine, lets a user capture an object with the browser's camera, upload photos or videos, or reuse photos from their Media Library.
2. At least 8 photos are needed, and the user is encouraged to submit as many as overlapping photos as possible. An upload can have up to 400 photos (30 MB each), or up to 10 videos / animated GIFs.
3. Before upload, photos are checked for blur, darkness / brightness and near-duplicates. The user can either fix them themselves or by using the website's Photo Editor.
4. Builds run in the background. The user can leave the page, follow progress in a build panel, cancel, and find the finished model in their Media Library.

### Reconstruction (backend)

5. The backend (Node.js / Express) receives uploads through a versioned REST API (`/api/v1`) and turns each one into a job.
6. For videos, frames are extracted first. Background removal is optional, but recommended for all methods.
7. COLMAP runs in the backend to work out the camera positions and a sparse point cloud.
8. A Gaussian splat model is trained with Brush on COLMAP's output. The result is recentred and saved as a `.ply` file.
9. Builds wait in a queue: each user runs one build at a time, and different users' builds run in parallel. An optional machine-wide limit can be set.
10. Each job's progress is saved to disk, so builds that were waiting resume after a restart. A build that was cut off is marked as interrupted instead of being left half-finished.
11. **Failsafe when COLMAP fails** (poor photo quality or overlap):
    - too few photos are refused at upload.
    - photo problems are flagged before upload.
    - a failed build tells the user why, with tips.
    - the user can retry with the same photos or open them in the Photo Editor.

### Storage and accounts

12. Job folders (photos, `status.json`, the `.ply` result) are stored on the machine that built them. Accounts, sessions, job ownership, scenes and feedback are stored in SQLite.
13. Each machine sends its finished jobs to a shared library on the VM, so a user's models appear on every machine, as long as the same user account is used, or the account is an admin.
14. Users sign in with email and password, or with Google. Passwords need at least 8 characters, an uppercase letter and a special character. Passwords can be reset by email. Each user only sees their own models, admins can see all of them.

### Engine and viewing

15. One C++ splat renderer draws the `.ply` models in two places:
    - the **desktop editor** (Qt / OpenGL), which opens models, arranges them into scenes and exports them.
    - the **website**, where the same renderer is compiled to WebAssembly (WebGL2).
16. The `.ply` reaches the engine in three ways:
    - downloaded through the API (the website, or the desktop editor signed in to the same account).
    - copied into the engine's samples folder.
    - listed from the VM's shared library.
17. The desktop editor can also build models on the same PC, with the same tools, without the server.

### Reliability, security and performance

18. Rate limits protect the API:
    - 600 requests a minute;
    - 10 builds an hour and 30 a day per user;
    - 60 model downloads an hour;
    - sign-up and sign-in are also limited per address.
19. Common errors are handled with clear messages and no crashes:
    - **no network:** a notice that the user is offline;
    - **server errors:** clear JSON error messages;
    - **missing data:** a removed model or photo is explained;
    - **crashes:** a page that crashes shows a Reload screen.
20. Uploaded files are checked by their content, not their name. Only JPEG and PNG photos, and only supported video formats, are accepted.
21. Every push runs CI: backend tests, ESLint, a C++ linter and Python checks. Stress tests (ramp, heavy load, soak) check how the backend behaves under load and over time.
22. Metrics are recorded for every build (phase times, training stats, hardware) and, on request, for the engine's frame times. They're shown in a metrics dashboard.