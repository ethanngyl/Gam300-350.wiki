**Team name:** CoDe-Fine

**Project title:** Genesis

## Members and roles

| Name | Program | Role | Main areas |
|---|---|---|---|
| Li Jiaming | UXGD | Product Manager | Product direction, milestone planning and scope, design reviews |
| Ethan Ng Yong Le | IMGD | Tech Lead | Technical direction, desktop editor, WebAssembly build of the renderer, metrics dashboard |
| Bryan Lim Jun Jie | IMGD | Frontend Champion | The website: capture, Photo Editor, Media Library, Scene Builder, account pages, phone layout, audio |
| Gabriel Sebastian Putra | IMGD | Backend Champion | REST API, accounts and sessions, build queue and jobs, shared library on the VM, API docs |
| Clement Ang Yang Ying | IMGD | Renderer Champion | Gaussian splat renderer: drawing, quality and performance |
| Xiong Yang | IMGD | COLMAP / Gaussian Champion | Reconstruction pipeline (COLMAP, Brush), background removal, `.obj` conversion |
| Gerard Lou Shi Khai | UXGD | UI/UX Designer | Figma designs for the website on desktop and phone, user flows, usability reviews |

## How we work

- **Repository:** one GitHub repository for the website, backend, engine and tools. Work happens on feature branches named after the Jira ticket, merged into the milestone branch (for example `M3-Staging`) through pull requests.
- **Reviews:** every pull request is reviewed by at least one other member before it is merged.
- **Checks:** GitHub Actions runs the backend tests, lint for the frontend, backend, Python tools and engine C++, and a frontend build on every push.
- **Tracking:** tasks are tracked in Jira by sprint; design work is reviewed in Figma.