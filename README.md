# Tenface

The web panel of [tenyard](https://github.com/enojen/tenyard), the Kubernetes-native runtime for
coding agents. It is a SvelteKit app in [`web/`](web), built as static files. It is made for the
phone first, and a wide screen shows a project as one desk view.

The panel only shows state; it does not change it. Its screens are the list of projects, a
project with its lanes, a lane with the tree of its tasks and the step of each task, and the
questions that the agents ask you. The backend is [Tenport](https://github.com/enojen/tenport).

Today the panel runs on sample data in the browser. The code has a client for a server: set
`VITE_TENFACE_SERVER` to the server's base URL when you start or build the panel. But that
client asks for paths that Tenport does not serve, such as `/stream` and
`/projects/{project}/lanes`. The panel also still shows a planner per project and a babysitter
per lane. Tenport replaced both with the lane on 2026-12-07, so the panel's model is older than
Tenport's. The panel has no image and no deploy yet.

[`PRODUCT.md`](PRODUCT.md) holds what the product is, and [`DESIGN.md`](DESIGN.md) how it looks.

```sh
cd web
corepack pnpm install
corepack pnpm dev        # the panel on localhost; add ?mock=offline to see the offline strip
corepack pnpm check      # types
corepack pnpm lint       # Biome: lint and format
corepack pnpm knip       # unused code and dependencies
corepack pnpm test       # unit tests
corepack pnpm test:e2e   # browser tests: the phone in WebKit, the desktop in Chrome
corepack pnpm build      # the static panel in web/build
corepack pnpm size       # after a build: fails when the JavaScript or CSS is over its budget
```

The workflow `.github/workflows/web.yml` runs these checks on each pull request that changes
`web/`.

## License

[FSL-1.1-ALv2](LICENSE).
