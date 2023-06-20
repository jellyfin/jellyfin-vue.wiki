# Contributing to Jellyfin Vue

Thank you for your interest in helping us develop the next generation of the Jellyfin web client.

This document will walk you through the various ways you can contribute to this project, as well as introduce the conventions used and guide you through setting up a development environment.

<p align="center">
<img alt="Logo Banner" src="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/branding/SVG/banner-logo-solid.svg?sanitize=true"/>
</p>

## Ways to contribute

There are several ways to contribute to Jellyfin Vue, in addition to writing code.

- We are always looking for talented UI/UX designers to help us make Jellyfin look good, and to help improve user experience.  
  If you are interested in discussing this with us, the ["UI & UX" category in the Discussions tab](https://github.com/jellyfin/jellyfin-vue/discussions?discussions_q=category%3A%22UI+%26+UX%22) is a great place to start.
- We have a [translation platform](https://translate.jellyfin.org/projects/jellyfin-vue/jellyfin-vue/#translations), if you want to help us provide a localized version of Jellyfin in as many languages as possible.
- You can [report bugs](https://github.com/jellyfin/jellyfin-vue/issues/) to help us fix issues with the client.

## Pull request process

Before making a pull request for a new feature, please open a discussion in the ["Features" category of the discussions tab](https://github.com/jellyfin/jellyfin-vue/discussions?discussions_q=category%3AFeatures).

Pull requests require reviews from members of the Jellyfin Web team before being merged. Please ensure that you respect code and commit message styles. Pre-commit hooks and Commitizen support are provided to help you.

Unattended pull requests will be marked as stale after a period of 90 days without activity, then closed after 14 days. This is meant to prevent abandoned pull requests from cluttering the review process.


## Development setup

- Install [Node.js LTS](https://nodejs.org/en/download) `>=18.12.0 <19.0.0`
- npm `>=8.19.2` (included in Node.js)
- Jellyfin Server `>=10.7.0`

## Getting Started

1. Clone or download this repository:

   ```bash
   git clone https://github.com/jellyfin/jellyfin-vue.git
   cd jellyfin-vue
   ```

2. Install the build dependencies in the project directory:

   ```bash
   npm install
   ```

3. Run development build:

   ```bash
   npm start
   ```

   The client will be available at <http://127.0.0.1:3000> by default.

### Build for production 🏗️

When you're ready to deploy the client, you must build it for production specifically:

```bash
npm run build
```

Build output will be available under the `src/dist` folder.

## Other build features 🗜️

### Running a production build

After building the client, you can serve it directly:

```bash
npm run serve
```

There's also a shortcut for building the production version of the client and serving it afterwards:

```bash
npm run prod
```

⚠️ _Although the build of the client is production-ready, the internal HTTP server should never be exposed directly to the internet and a proper webserver like Nginx should always be used instead._

## Tauri

We use [Tauri](https://tauri.app/) to provide a cross platform desktop app and in future Android and iOS Apps. (No builds available at this point!)

### Initial setup

- Tauri is build with [Rust](https://www.rust-lang.org/). So you need to install [Tauri Prerequisites](https://tauri.app/v1/guides/getting-started/prerequisites).
- Install additional Tauri deps with `npm install -w tauri`
- Create Tauri icons with `npm run tauri:icon -w tauri`

### Building

For development use `npm run tauri:dev -w tauri` \
Build for production `npm run tauri:build -w tauri`

## Conventions

This repository uses the [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) convention for commit messages.

### Code style

This repository uses [Prettier](https://prettier.io/) for automatically formating code. In addition, [ESLint](https://eslint.org/) rules are provided to help you enforce good practices.

The project is written in [TypeScript](typescriptlang.org/), and using strongly typed code is recommended and expected, where possible.

### Tests

We use [Jest](https://jestjs.io/) for unit testing. For testing Vue components, usage of [vue-testing-library](https://testing-library.com/docs/vue-testing-library/intro/) is preferred.

When writing tests, we follow some conventions in regards to messages:

- The messages for `it()` always start with a lowercase letter
- They describe the test case in detail
- Only one thing is tested per test case (If you are testing multiple branches, you would have one test case per branch)
- The `describe()` block should contain the name of the component, store or mixin being tested

#### Vue components

```typescript
describe('component: ComponentName', () => {
  it('shows the text "Lorem Ipsum"', (): void => {
    // Your test logic goes here
  });
});
```

#### Mixins

```typescript
describe('mixin: myMixin', () => {
  it('does this when passed that value', () => {
    // Your test logic goes here
  });
});
```
