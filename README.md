# zdev Express Template

A starter template for [zdev](https://github.com/0ploy/zdev) that creates an Express.js project with a working local development environment.

## What's included

- Node.js 26 (LTS, Alpine) with pnpm 12, built from `.zdev/Dockerfile`
- Express 5 hello world app (ES modules), restarted on every change by `node --watch`
- HTTPS at `https://<project>.<your zdev domain>` via zdev's shared router
- File sync on macOS, with `node_modules` kept inside the container

## Usage

```bash
zdev create express my-app
cd my-app
zdev start
```

`zdev start` installs the dependencies and runs the app at `https://my-app.0ploy.dev` (with zdev's default domain; `zdev open` opens it).

In the zdev desktop app, **New project** (the + next to *This Mac*) does the same: choose *express*, a name and a folder, and the app creates and starts the project.

## How it works

This template ships its source (`app.js`, `package.json`), so there is nothing to scaffold. On every boot the container runs `pnpm install` and starts the app. Because the install happens at boot, a teammate can **clone the project and run `zdev start`**: dependencies, and any package changes pulled since, are installed automatically.

Edit `app.js` on your machine and the change is live right away, no restart needed.

## Commands

Project commands live in `.zdev/run/` and run with [`zdev run`](https://github.com/0ploy/zdev/blob/main/docs/project-commands.md):

```bash
zdev run pnpm add <package>   # pnpm in the app container (add, remove, update, ...)
zdev run                      # list the project's commands
```

The everyday zdev commands:

```bash
zdev open                     # the app in the browser
zdev logs app                 # the app's output
zdev exec app sh              # a shell in the app container
zdev stop                     # stop the project (zdev start brings it back)
```

## Project structure

```
my-app/
  .zdev/
    config.yaml            # zdev project configuration
    Dockerfile             # Node 26 + pnpm
    run/
      pnpm.toml            # zdev run pnpm ...
  app.js                   # Express hello world
  package.json             # Dependencies
  pnpm-workspace.yaml      # pnpm settings (allows packages' build scripts)
  .gitignore
```

## Requirements

- [zdev](https://github.com/0ploy/zdev/blob/main/docs/installation.md) installed
- Docker running (Docker Desktop, OrbStack or Colima)

## Learn more

Want to create your own template? See the [Template Authoring Guide](https://github.com/0ploy/zdev/blob/main/docs/templates.md).
