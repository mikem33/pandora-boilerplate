# pandora-boilerplate

A modern **HTML5 Boilerplate** to start your next project with a simple yet powerful development environment.

This boilerplate provides a clean separation between your **development files** (in the `source` folder) and **production-ready output** (in the `build` folder). It uses [Stylus](http://stylus-lang.com) for CSS preprocessing and [Vite](https://vitejs.dev) as the modern build tool and dev server.

## Prerequisites

- **Node.js 22+** (see `.nvmrc` for the pinned version)
- **npm** or **pnpm** (pnpm recommended for faster installs)

## Starting a New Project

Use the boilerplate as scaffolding only, without its history or its changelog:

1. Shallow-clone it from GitHub into the new project's folder and drop its history:
   ```bash
   git clone --depth 1 https://github.com/mikem33/pandora-boilerplate.git my-project
   cd my-project && rm -rf .git
   ```
2. Replace `CHANGELOG.md` with the project's own: keep the header and an empty `## [Unreleased]` section. This changelog belongs to the boilerplate.
3. In `package.json`, set the project's `name`, `description` and `repository`, and `"version": "0.1.0"`.
4. Start the new history and name the boilerplate version it comes from:
   ```bash
   git init -b main
   git add -A && git commit -m "Start from pandora-boilerplate vX.Y.Z (<short hash>)"
   ```
5. When the first version is ready, log it as `## [0.1.0]` in the changelog with the link references `[Unreleased]: <repo>/compare/v0.1.0...HEAD` and `[0.1.0]: <repo>/releases/tag/v0.1.0`, then tag it with `git tag -a v0.1.0 -m "Release v0.1.0"`. From then on, `npm run release` handles versions.

## Getting Started

1. Install dependencies:
```bash
npm install
# or
pnpm install
```

2. Start the development server:
```bash
npm run dev
# or
pnpm dev
```

The dev server will be available at `http://localhost:5173` by default.

## Development

The development workflow is streamlined with Vite's instant HMR (Hot Module Replacement):

- **CSS Compilation**: Place your `.styl` files in `source/assets/css/` and they'll be automatically compiled to CSS
- **JavaScript**: Your scripts in `source/assets/javascript/` are bundled and optimized
- **Live Reload**: Changes are reflected instantly in the browser

### Available Scripts

- `npm run dev` — Start the development server with hot reload
- `npm run build` — Build the project for production (output in `build/` folder)
- `npm run preview` — Preview the production build locally
- `npm run release <major|minor|patch>` — Cut a release (see [Releasing](#releasing))
- `npm run prod` — Build and publish to the `prod` branch (see [Deploying](#deploying))

### Custom Hostnames

You can access the dev server from custom hostnames by configuring them in `vite.config.js`. This is useful for testing cross-origin scenarios or accessing the dev server from Docker containers.

## Production Build

When ready to deploy, generate the optimized production build:

```bash
npm run build
```

This will create a `build` folder containing all necessary files ready for deployment.

## Releasing

Versions follow [Semantic Versioning](https://semver.org) and are tagged as `vX.Y.Z`.

1. Log changes under `## [Unreleased]` in `CHANGELOG.md` as you work.
2. Run `npm run release <major|minor|patch>`. It bumps `package.json`, turns `[Unreleased]` into the dated version section, commits `Release vX.Y.Z` and creates an annotated tag. Extra arguments are passed to `git commit`.
3. Push with `git push --follow-tags`.

Tags live on the source branch. In a project deployed with `npm run prod`, publish a GitHub Release for a version only once it is in production.

## Deploying

The production build is published to an orphan `prod` branch, so a server can deploy it with a plain `git pull` and no build step.

Run `npm run prod`. It:

1. Refuses to run if the working tree has uncommitted changes, so only committed code is published.
2. Sets up `build/` as a git worktree of `prod` (creating the orphan branch on first use). If `build/` already exists as a plain folder, delete it first.
3. Runs `npm run build`.
4. Commits the build as `Build <version>` (from `git describe --tags`, e.g. `Build v2.0.0-3-gabc1234`) and pushes `prod` to `origin`. If nothing changed, it stops without committing.

It never pushes your source branch or tags; it only warns when your current branch isn't pushed yet.

## Project Structure

```
pandora-boilerplate/
├── source/              # Development files
│   ├── assets/
│   │   ├── css/
│   │   │   ├── style.styl  # Stylus entry point
│   │   │   └── styl/       # Stylus partials
│   │   └── javascript/
│   │       └── main.js     # JavaScript entry point
│   └── index.html      # Main HTML entry point
├── build/              # Production build output (generated)
├── vite.config.js      # Vite configuration
└── package.json        # Project metadata and scripts
```

## Tech Stack

- **Build Tool**: [Vite](https://vitejs.dev) 6.x
- **CSS Preprocessor**: [Stylus](http://stylus-lang.com) 0.64
- **Runtime**: Node.js 22+

## License

ISC — See package.json for more details