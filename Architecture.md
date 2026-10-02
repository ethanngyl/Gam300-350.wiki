# Architecture

High-level flow of data through the system:

1. **Frontend (web/React)** — captures 30–60 photos of an object via the browser's camera, drag-and-drop, or file upload. Sends the photo batch to the backend.
2. **Backend** — runs COLMAP on the photo batch to recover camera poses and a sparse point cloud, then trains a Gaussian Splat model on top of that output. Produces a `.ply` file once training finishes.
3. **Engine** — loads the `.ply` file and renders the reconstructed object.

The frontend and backend are developed as independent, standalone pieces connected by an upload bridge; the backend and engine are connected by a second bridge that delivers the finished `.ply`.

*(Expand this page with an actual diagram and more detail as the architecture firms up — this is a starting skeleton based on the PDD.)*
```mermaid
flowchart LR
  user(["Browser user"])
  team(["Teammate on the shared link"])
  desk(["Desktop user"])

  subgraph web["Web app · React + Vite<br/>Bryan, Xiong Yang"]
    shell["App shell, Home, TopNav, SceneBuilder<br/><b>Bryan</b>, Xiong Yang"]
    capture["CameraCapture, PhotoEditor<br/><b>Bryan</b>"]
    yt_ui["YoutubeIngest<br/><b>Ethan Ng</b>"]
    gallery["ImageGallery, Library<br/><b>Gabriel</b>, Bryan"]
    viewer["SplatViewer · three.js + gaussian-splats-3d<br/><b>Xiong Yang</b>"]
  end

  subgraph backend["Backend · Node + Express, port 5005"]
    api["HTTP API · server.js<br/>/upload, /jobs, /jobs/:id, result.ply, /wiki<br/><b>Gabriel</b>, Xiong Yang"]
    persist["Job persistence · status.js + scan.js<br/><b>Gabriel</b>"]
    pipe["Pipeline engine · pipeline.js + config.js<br/>in-memory jobs map, child-process control<br/><b>Xiong Yang</b>, Gabriel, Ethan Ng"]
  end

  subgraph tools["Python tools · tools/"]
    ytpy["youtube_frames.py · yt-dlp + OpenCV<br/><b>Ethan Ng</b>"]
    norm["normalize_ply.py<br/><b>Ethan Ng</b>"]
  end

  subgraph data["Data stores · local disk"]
    jobsdir[("jobs/&lt;id&gt;/<br/>images/, status.json,<br/>database.db, sparse/")]
    outdir[("jobs/&lt;id&gt;_out/<br/>splat_*.ply, result.ply")]
    wikidir[("~/wiki/*.md")]
    samples[("Engine samples folder<br/>*.ply")]
  end

  subgraph ext["External tools and services"]
    colmap["COLMAP · camera poses (CUDA optional)"]
    brush["Brush · splat training (GPU)"]
    youtube["YouTube"]
    cf["Cloudflare quick tunnel"]
  end

  subgraph engine["Native engine · C++20, Qt6, OpenGL, ImGui<br/><b>Ethan Ng</b>, ExpGamer"]
    eng_ui["MainWindow, Viewport, InputManager<br/><b>Ethan Ng</b>"]
    eng_splat["SplatLoader, SplatModel, SplatRenderer<br/><b>ExpGamer</b>, Ethan Ng"]
  end

  subgraph deliver["Build and deploy"]
    gha["GitHub Actions CI/CD · self-hosted runner<br/><b>Gabriel</b>"]
    vm["Team VM · pm2 'server'"]
    docker["Docker image + compose<br/><b>Ethan Ng</b>"]
    launch["start.bat / start.sh, get-tools<br/><b>Ethan Ng</b>, Xiong Yang"]
  end

  user --> web
  team -->|HTTPS| cf -->|HTTP| api
  web -->|"fetch: POST /upload, POST /jobs/from-youtube,<br/>GET /jobs/:id (poll), DELETE /jobs/:id"| api
  viewer -->|"GET result.ply (Range)"| api
  api -->|"serves built app (dist)"| web
  api --> persist
  api -->|"start / cancel (fire-and-forget)"| pipe
  persist <-->|"read / write status.json"| jobsdir
  api -->|"multer writes photos"| jobsdir
  api -->|"reads markdown"| wikidir
  pipe -->|spawn| ytpy
  ytpy -->|"download video"| youtube
  ytpy -->|"frames"| jobsdir
  pipe -->|"spawn: features, matching, mapper"| colmap
  colmap <--> jobsdir
  pipe -->|"spawn: train"| brush
  brush -->|"export .ply"| outdir
  pipe -->|spawn| norm
  norm -->|"result.ply"| outdir
  pipe -->|"copy result"| samples
  desk --> engine
  eng_ui --> eng_splat
  eng_splat -->|"load *.ply"| samples
  gha -->|"git pull, npm ci, build, pm2 restart"| vm
  vm -. runs .-> api
  docker -. packages .-> api
  launch -. starts .-> api
```