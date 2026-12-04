# syntax=docker/dockerfile:1
# Multi-stage build for apps/frontend: build the static bundle with Node,
# then serve it with nginx (no Node runtime in the final image).
#
# Build (from repo root, so the build context includes the workspace lockfile):
#   docker build -f apps/frontend/Dockerfile -t call-center-frontend .
# Run (Railway/containers inject $PORT; default to 8080 locally):
#   docker run --rm -p 8080:8080 -e PORT=8080 call-center-frontend

FROM node:24-alpine@sha256:da569d43a16b0fb87cfd57abdbf55e8bf7175a19683ebca4328bbddb68061a4c AS build

WORKDIR /app

COPY package.json package-lock.json ./
COPY apps/frontend/package.json apps/frontend/package.json
RUN npm ci

COPY apps/frontend apps/frontend
# VITE_SERVICE_MODE is a Vite *build-time* value (baked into the static bundle, see
# src/services/provider.tsx) -- a deployed image must never fall back to the in-memory mock
# adapter, so this is fixed here rather than left to a Railway runtime env var.
ENV VITE_SERVICE_MODE=http
RUN npm run build --workspace @call-center/frontend

FROM nginx:1.31-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae AS runtime

COPY apps/frontend/nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/apps/frontend/dist /usr/share/nginx/html

ENV PORT=8080
# host:port of the API service, substituted into the nginx template at container start
# (nginx's own envsubst entrypoint step, so this stays a runtime value unlike VITE_SERVICE_MODE
# above). Railway sets this per-environment via a variable reference, e.g.
# API_UPSTREAM=${{api.RAILWAY_PRIVATE_DOMAIN}}:8000 -- see _docs/deployment.md. The default here
# only matters for a local `docker run`.
ENV API_UPSTREAM=localhost:8000
# Turns on the base image's built-in /docker-entrypoint.d/15-local-resolvers.envsh, which reads
# the container's own nameserver(s) from /etc/resolv.conf into $NGINX_LOCAL_RESOLVERS before the
# envsubst templating step runs -- used by default.conf.template's `resolver` directive so the
# /api/ proxy re-resolves API_UPSTREAM instead of caching whatever it resolved to at nginx
# startup (see comment there for why that caching is the actual bug, not just a hardening nice-to-have).
ENV NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1
EXPOSE 8080
