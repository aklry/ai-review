FROM node:24-bookworm-slim AS dependencies
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates openssl \
    && rm -rf /var/lib/apt/lists/*
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/contracts/package.json packages/contracts/
COPY packages/agent-core/package.json packages/agent-core/
COPY apps/api/package.json apps/api/
RUN npm install --global "$(node -p 'require("./package.json").packageManager')" \
    && HUSKY=0 pnpm install --frozen-lockfile \
    && pnpm --filter @interview-assistant/api exec prisma version

FROM dependencies AS build
COPY tsconfig.base.json ./
COPY packages/contracts packages/contracts
COPY packages/agent-core packages/agent-core
COPY apps/api apps/api
# Prisma reads DATABASE_URL while loading its config, even for offline generation.
RUN DATABASE_URL=postgresql://build@localhost/build pnpm --filter @interview-assistant/api prisma:generate \
    && pnpm --filter @interview-assistant/api... run build

FROM dependencies AS runtime
ENV NODE_ENV=production
COPY --from=build /app/packages/contracts/dist packages/contracts/dist
COPY --from=build /app/packages/agent-core/dist packages/agent-core/dist
WORKDIR /app/apps/api
COPY --from=build /app/apps/api/dist dist
COPY --from=build /app/apps/api/prisma prisma
COPY --from=build /app/apps/api/prisma.config.ts ./
USER node
EXPOSE 3000
CMD ["sh", "-c", "./node_modules/.bin/prisma migrate deploy && exec node dist/main.js"]
