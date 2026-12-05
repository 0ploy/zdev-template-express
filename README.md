# zdev Express Template

[Express](https://expressjs.com) is a minimal web framework for Node.js. This [zdev](https://github.com/0ploy/zdev) template creates a small Express app that restarts on every change, served over HTTPS.

## Quickstart

```bash
zdev create express my-app
cd my-app
zdev start
```

Or in the zdev desktop app: **New project** → *express*.

Then the app runs at `https://my-app.0ploy.dev` (`0ploy.dev` is zdev's default domain; `zdev open` opens it).

## Services

| Service | What | Access |
|---|---|---|
| `app` | Node.js 26, pnpm 12, Express 5 (`node --watch app.js`) | the URL above, `zdev exec app sh` |

## Commands

```bash
zdev run pnpm add <package>    # pnpm in the container
zdev run                       # all project commands
```

Edit `app.js` and reload: `node --watch` restarts the app.

## Further information

- **How it starts:** the template ships its source (`app.js`, `package.json`). Every `zdev start` runs `pnpm install` and starts the app, so a teammate who clones the project just runs `zdev start`.
- **Image:** `.zdev/Dockerfile`: Node.js 26 with pnpm, pinned.
- **Logs:** `zdev logs app`.

[Express docs](https://expressjs.com) · [zdev docs](https://github.com/0ploy/zdev) · [Template authoring guide](https://github.com/0ploy/zdev/blob/main/docs/templates.md)
