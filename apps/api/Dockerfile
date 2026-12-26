FROM node:22-alpine

RUN apk add --no-cache wget
RUN corepack enable && corepack prepare pnpm@12.30.1 --activate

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
