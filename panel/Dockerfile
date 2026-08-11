FROM node:22-slim AS deps
WORKDIR /app

ARG SYNC_PANEL_REPO=https://github.com/ufukpalavar52/sync-panel.git

RUN apt-get update && apt-get install -y git && git clone ${SYNC_PANEL_REPO} ./ && npm install

FROM node:22-slim AS builder
WORKDIR /app
COPY --from=deps /app /app
RUN npm run build

FROM node:22-slim AS runner
WORKDIR /app
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

ENV NODE_ENV production

CMD ["npm", "start"]