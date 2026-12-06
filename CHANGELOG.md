# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `prod` script to publish the production build to an orphan `prod` branch through a `build/` worktree

### Fixed
- Web app manifest icons, broken in dev and in the build since the March 2025 favicon set: their `src` now point at `/favicons/…` (the public dir root), and so do the favicon and manifest `<link>` tags, which no longer trigger Vite warnings or duplicate the files in `build/assets/`
- Title closing lines in `_main.styl` and `_fonts.styl`, which didn't match the other Stylus files

## [2.0.0] - 2026-11-08

### Changed
- **BREAKING: Migrated from Gulp to Vite** — Complete modernization of the build toolchain
  - Replaced Gulp with Vite 6.x for significantly faster builds and hot module replacement
  - Updated npm scripts: `dev`, `build`, and `preview` now use Vite instead of Gulp tasks
  - Created `vite.config.js` with proper root, publicDir, and build output configuration
  - `package.json` main field changed from `gulpfile.js` to `source/index.html`
- **BREAKING: Flattened the Gulp-era `compile/` folders** — the Stylus entry point is now `source/assets/css/style.styl` (partials stay in `css/styl/`) and the JavaScript entry point is `source/assets/javascript/main.js`
- Upgraded Stylus to 0.64.0 and set Vite to ^6.1.6
- CSS reorganization: cleaned up unused styles and added responsive sizing for default `<p>` and `<h>` tags
- Updated to modern CSS custom property syntax

### Added
- Custom hostname support in the dev server via `vite.config.js` (useful for Docker and cross-origin testing)
- `.nvmrc` pinning Node 22
- `pnpm release` script to cut a version: bumps `package.json`, dates the changelog, commits and tags

### Removed
- Gulp and its plugins (gulp, gulp-watch, gulp-stylus, gulp-concat, gulp-uglify, gulp-notify) and `gulpfile.js`
- `source/assets/javascript/javascript.js` — leftover Gulp concatenation output, no longer referenced
- `pnpm-lock.yaml` from the repository (now in `.gitignore`)
- modern-normalize dependency, back to the custom `_normalize.styl`
- Compiled CSS from version control
- Browser-specific hacks, old IE support and `!important` flags

### Fixed
- Vite dev server reachable from custom Docker hostnames
- pnpm build approvals in `pnpm-workspace.yaml`
- `font-url` mixin now returns a root-relative path (`/assets/fonts/`), so `webfont` resolves fonts regardless of where the Stylus entry point lives

## [1.1.6] - 2024-01-17

Last Gulp-based release. See git history for details on this and earlier releases.

[Unreleased]: https://github.com/mikem33/pandora-boilerplate/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/mikem33/pandora-boilerplate/compare/v1.1.6...v2.0.0
[1.1.6]: https://github.com/mikem33/pandora-boilerplate/releases/tag/v1.1.6
