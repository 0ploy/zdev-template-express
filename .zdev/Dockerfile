# Express dev image: Node 26 with pnpm.
#
# Node 25 and newer no longer ship corepack, so pnpm is installed from npm,
# pinned, once at build time (zdev rebuilds when this file changes).
FROM node:26-alpine

RUN npm install -g --allow-scripts=pnpm pnpm@12.26.0 && rm -rf /root/.npm

WORKDIR /app
