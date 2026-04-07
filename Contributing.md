Thank you for your interest in helping us develop a new generation Jellyfin Web client!

This document will walk you through the various ways you can contribute to this project, as well as introduce the conventions used and guide you through setting up a development environment.

<p align="center">
<img alt="Logo Banner" src="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/branding/SVG/banner-logo-solid.svg?sanitize=true"/>
</p>

## Ways to contribute 🤝

We welcome all contributions and pull requests!

### Translations 🌐

Head over [our translation platform](https://translate.jellyfin.org/projects/jellyfin-vue/jellyfin-vue/)

If your language is not listed there, please take a look at [this thread](https://github.com/jellyfin/jellyfin-vue/discussions/2184).

### Code 🧮

* We follow the **[fork and PR](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)** paradigm, as in [all Jellyfin's projects](https://jellyfin.org/docs/general/contributing#developing-code).
* If you have larger changes in mind, split them up in smaller PRs as much as possible.
You can also open a GitHub Discussion or reach with us in Matrix to talk about the implementation details or the review process.
* Before making a pull request for a big new feature, please open a discussion in the [*Features* category of the discussions tab](https://github.com/jellyfin/jellyfin-vue/discussions?discussions_q=category%3AFeatures).
* Pull requests require reviews from members of the Jellyfin Web team before being merged.
* This repository uses the [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) convention for commit messages. **It's mandatory to follow this convention, we want a clear commit history!**
* Please ensure that you respect code and commit message styles, otherwise pull request checks will fail and the review process will be longer.
* This repository uses [ESLint](https://eslint.org/) for automatically formating code and enforcing good practices.
* The project is written in [TypeScript](typescriptlang.org/), and using strongly typed code is recommended and expected, where possible.
* The recommended IDE is [Visual Studio Code](https://code.visualstudio.com/). We also have ready to use templates for [Codespaces](https://github.com/features/codespaces) and [devcontainers](https://containers.dev/)

### Donations 💰

You can help the Jellyfin project as a whole pay for server and API expenses through our [OpenCollective](https://opencollective.com/jellyfin).

If you want to strictly donate to the developers of Jellyfin Vue, check [our top contributors](https://github.com/jellyfin/jellyfin-vue/graphs/contributors) and sponsor whoever you want.

The maintainers/leaders of the development of every Jellyfin project (including Jellyfin Vue) are listed [here](https://github.com/jellyfin/jellyfin-meta/blob/master/jellyfin-team.md#subproject-leaders).

### Bug squashing 🐛 and general feedback 💡
* You can [report bugs](https://github.com/jellyfin/jellyfin-vue/issues/) to help us fix issues with the client.
* We are always looking for talented UI/UX designers to help us make Jellyfin look good, and to help improve user experience.  
  If you are interested in discussing this with us, the ["UI & UX" category in the Discussions tab](https://github.com/jellyfin/jellyfin-vue/discussions?discussions_q=category%3A%22UI+%26+UX%22) is a great place to start.

## Development setup 🛠

This repo has 2 components:
* **Frontend**: This is the client per-se. Currently we just ship to web browsers, but this separation of concern is here to bridge the gap for future implementations to other runtimes (like React Native does with React) or in a micro-frontend setup. **This is what you're probably looking for when doing changes**.
* **Tauri**: Tauri is a cross-platform runtime for web applications. **Currently experimental**.

### Global prerequisites

- Install [Node.js LTS](https://nodejs.org/en/download) `>=24.11.0 <25.0.0`
- corepack `>=0.34.6` (included in Node.js)
- Jellyfin Server `>=10.7.0`

### Frontend

1. Clone or download this repository:

   ```bash
   git clone https://github.com/jellyfin/jellyfin-vue.git
   cd jellyfin-vue
   ```

2. Move to the `frontend` directory:

   ```bash
   cd packages/frontend
   ```

3. Install the build dependencies in the project directory:

   ```bash
   corepack pnpm i --frozen-lockfile
   ```

4. Run development build:

   ```bash
   corepack pnpm start
   ```

   The client will be available at <http://127.0.0.1:3000> by default.

#### Build for production 🏗️

When you're ready to deploy the client, you must build it for production specifically:

```bash
corepack pnpm build
```

Build output will be available under the `frontend/src/dist` folder.

#### Other build features 🗜️

##### Running a production build

After building the client, you can serve it directly:

```bash
corepack pnpm serve
```

There's also a shortcut for building the production version of the client and serving it afterwards:

```bash
corepack pnpm prod
```

⚠️ _Although the build of the client is production-ready, the internal HTTP server should never be exposed directly to the internet and a proper webserver like Nginx should always be used instead._

### Tauri

#### Initial setup

1. Tauri is built with [Rust](https://www.rust-lang.org/). You need to install [Tauri Prerequisites](https://tauri.app/v1/guides/getting-started/prerequisites).
2. Change to the `tauri` directory:

   ```bash
   cd tauri
   ```
3. Install JavaScript dependencies:

   ```bash
   corepack pnpm i --frozen-lockfile
   ```
At this point, you can use the same commands you already used in `frontend` for running the development and production build!

## Directory structure

## Directory structure

This repository is a pnpm monorpeo with multiple packages:

* `packages`
   * `frontend` - The Vue-based web client (single-page application). Contains the app source, public assets, Vite build config, Storybook stories and typings; primary user-facing application.
   * `configs` - Shared configuration presets and utilities (TypeScript, ESLint, UnoCSS, Storybook) consumed by other packages to keep defaults consistent across the monorepo.
   * `i18n` - Localization tools and language string bundles (JSON files) used by the frontend and components; includes helpers for build-time integration.
   * `shared` - Shared utilities across multiple packages.
   * `ui-toolkit` - Our in-house UI component library: Reusable components, design tokens and composition utilities; includes Storybook for component development.
   * `tauri-runtime` - Runtime glue and integrations specific to Tauri desktop builds (window helpers, fullscreen handling, etc.).
   * `vite-plugins` - Custom Vite/Rollup plugins and build helpers used by the repo's build pipeline.
   
* `packaging/tauri` - Tauri-related source files
