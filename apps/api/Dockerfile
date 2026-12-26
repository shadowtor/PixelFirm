FROM node:22-alpine
# Base images lag behind on security fixes. shortcut: a cached layer keeps old packages, change this line to force a refresh.
RUN apk upgrade --no-cache

RUN apk add --no-cache wget
RUN corepack enable && corepack prepare pnpm@12.30.1 --activate
# Nothing here runs npm, and its bundled packages keep getting flagged by image scans.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

WORKDIR /app

COPY . .

RUN pnpm install --frozen-lockfile --prod

RUN chown -R node:node /app
USER node

EXPOSE 3000

# Third CEO_DEV_AUTH_BYPASS guard: env.ts refuses to boot with the bypass on
# when NODE_ENV is production.
ENV NODE_ENV=production

CMD ["pnpm", "--filter", "api", "start"]
