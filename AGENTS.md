# AGENTS.md

## Project

Junction is a GNOME desktop app (app id `re.sonny.Junction`) that pops up a chooser so the user can pick which application opens a file or link. It is written in GJS (GNOME JavaScript) with GTK 4 and libadwaita, and packaged as a Flatpak. This repository is a fork (`dkocich/Junction`) of `sonnyp/Junction`.

## Stack and versions

- Language: JavaScript (ES modules, `"type": "module"`), run by `gjs`. UI templates in Blueprint (`.blp`).
- Toolkit: GTK 4, libadwaita, GLib/Gio, libportal (`Xdp`). Flatpak runtime: `org.gnome.Platform` `51` (see `re.sonny.Junction.json`).
- Build system: Meson + Ninja (`meson.build`, `meson_version >= 0.59.0`). Project version is in `meson.build` (currently 1.13).
- Dev tooling (npm, `package.json`): eslint 9, prettier 3, `@prettier/plugin-xml`, husky 9, lint-staged.
- Git submodule: `troll` (https://github.com/sonnyp/troll.git) provides `gjspack` (used by the build) and the `tst` test runner. Clone with `--recursive`, or run `git submodule update --init`.

## Commands

All of these exist in `Makefile`, `package.json` or `README.md`.

- Install dev dependencies: `npm install` (the `prepare` script runs `husky install`).
- Run from source for development: `make dev` (compiles GSettings schemas in `./data`, then runs `./src/local.js`). In the running window, `<Primary><Shift>Q` restarts it and `<Primary><Shift>I` opens the GTK inspector.
- Build and install locally: `make build` (runs `meson --prefix ${PWD}/install build` then `ninja -C build install`).
- Run the built app on the host: `make run-host`.
- Flatpak build and install: `make flatpak`. Bundle: `make bundle`.
- Lint: `./node_modules/.bin/eslint --cache .`
- Format: `npx prettier --write <files>` (lint-staged runs eslint `--fix` on `*.js` and prettier on `*.{xml,css,md,yml,yaml,json}`).
- Full test suite: `make test`. It runs eslint, then `./troll/tst/bin.js test/*.test.js`, then `desktop-file-validate` on `data/re.sonny.Junction.desktop` through the `org.gnome.Sdk//49` flatpak, then `flatpak-builder --show-manifest re.sonny.Junction.json`.
- Unit tests only: `./troll/tst/bin.js test/*.test.js` (needs the `troll` submodule and `gjs`, `gtk4`, `libadwaita` installed).
- Git hooks (husky): `pre-commit` runs `npx lint-staged`; `pre-push` runs `make test`. Do not bypass them with `--no-verify`.

Not verified here (no builds or installs were run when this file was written): that `make test` passes in a fresh environment. It needs `flatpak`, the GNOME SDK, `desktop-file-utils`, `gjs`, `gtk4-devel` and `libadwaita-devel` (see the Development section of `README.md`).

## Directory map

- `src/` - application code. `main.js` is the entry; `application.js`, `window.js`, `welcome.js`, `about.js`, `AppButton.js`, `Entry.js`, `ShortcutsWindow.js` are the UI/logic; `util.js` and `common.js` are helpers; `*.blp` are Blueprint UI templates; `style.css` is the stylesheet; `importmap.json` is the import map used by gjspack; `local.js` is the dev launcher; `bin.js` and `junction` are launcher scripts configured by Meson; `meson.build` packs the sources into a gresource.
- `data/` - desktop file, GSettings schema (`re.sonny.Junction.gschema.xml`), metainfo (AppStream), D-Bus service file, icons and screenshots.
- `test/` - unit tests (`*.test.js`) using the `tst` runner from `troll`. `test/assert.js` and `test/uvu.js` are vendored and excluded from lint.
- `build-aux/flatpak/` - Flatpak patches (for example `glib-appinfo.patch`).
- `troll/` - git submodule. Do not edit.
- `re.sonny.Junction.json` - Flatpak manifest. `meson.build` - top-level Meson file. `Makefile` - task entry points.
- `notes.md`, `Junction.doap` - maintainer notes and project metadata.

## Conventions

- Language is JavaScript as ES modules using `import ... from "gi://..."` for GObject Introspection libraries. Keep the existing import style.
- Formatting is enforced by prettier (`.prettierrc.yaml`: `trailingComma: all`, otherwise defaults, so double quotes and semicolons) and `.editorconfig` (LF, UTF-8, 2-space indent, final newline, tabs only in `Makefile`).
- Lint is `eslint.config.mjs` (`eslint:recommended`, `plugin:import`, prettier plugin). Fix lint errors instead of disabling rules.
- File naming: classes and widgets use PascalCase (`AppButton.js`, `ShortcutsWindow.blp`); other modules use lowercase (`util.js`, `window.js`). Tests are `test/<module>.test.js`.
- Commit messages in history are short, capitalised imperative sentences without a type prefix, sometimes ending with a PR number, for example `Use system accent color`, `Hold application only for the primary instance (#214)`, `bump glib`, `v1.13`.
- User-visible strings are translated (Weblate); keep strings translatable and do not hand-edit generated `.po`/`.pot` files.

## Never do

- Never commit secrets, tokens, keys or `.env*` files. Never print or quote them.
- Never edit files under `troll/` (submodule), `node_modules/`, `build/`, `install/`, `flatpak/`, `repo/`, or the vendored `test/assert.js` and `test/uvu.js`. Do not commit build output (`*.gresource`, `Junction.flatpak`, `.eslintcache`).
- Never hand-edit `package-lock.json`; change it only by running npm.
- Never bump the version in `meson.build`, change the app id, or edit `data/re.sonny.Junction.metainfo.xml` release entries unless the task is explicitly a release.
- Never push to `main` and never force-push. Work on a branch and open a pull request against `dkocich/Junction` (this is a fork: pass `--repo dkocich/Junction` to `gh`, otherwise `gh` targets the upstream project).
- Never invent build or test commands; use only the ones listed above.
