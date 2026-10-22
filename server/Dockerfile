ARG BASE_IMAGE=oven/bun:1
FROM ${BASE_IMAGE} AS base
WORKDIR /app

FROM base AS build
RUN --mount=source=package.json,target=package.json \
    --mount=source=bun.lock,target=bun.lock \
    bun install --frozen-lockfile

RUN --mount=source=package.json,target=package.json \
    --mount=source=bun.lock,target=bun.lock \
    --mount=source=tsconfig.json,target=tsconfig.json \
    --mount=source=src,target=src \
    bun run build

FROM base AS deploy
LABEL org.opencontainers.image.source=https://github.com/jason0x43/spellingbeeplus
LABEL org.opencontainers.image.description="A sync server for SpellingBeePlus"
LABEL org.opencontainers.image.licenses="MIT"
ARG BASE_IMAGE
LABEL org.opencontainers.image.base.name=${BASE_IMAGE}
COPY --from=build /app/server server
COPY public public/

USER bun
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD [ "bun", "-e", "const r = await fetch(`http://localhost:${process.env.API_PORT ?? 3000}/hello`); process.exit(r.ok ? 0 : 1)" ]
ENTRYPOINT [ "./server" ]
