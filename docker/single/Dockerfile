# Single-container mode: Node (API+DNS) + Unbound + Postgres in one image.
# This is intentionally similar to the "appliance" style of Pi-hole / AdGuard Home.
# For production hardening you may later split DB out again.

FROM node:22-bookworm

# Version shown in the UI (/api/version). The CI pipeline injects this from the release tag.
ARG SENTINEL_VERSION=

# Build stage uses dev deps (Vite/TS). Runtime NODE_ENV is set later.
ENV NODE_ENV=development
ENV PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1
ENV UPSTREAM_DNS=127.0.0.1:5335
ENV FRONTEND_ORIGIN=http://localhost:8080



# Install unbound + postgres + supervisor + tailscale deps.
# `apt-get upgrade` pulls the Debian security updates that are newer than the base image.
RUN apt-get update \
  && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
  && apt-get install -y --no-install-recommends \
    unbound \
    dns-root-data \
    postgresql \
    postgresql-contrib \
    supervisor \
    ca-certificates \
    curl \
    gnupg \
    iptables \
    iproute2 \
  && rm -rf /var/lib/apt/lists/*

# Prepare a writable location for Unbound's auto-updated DNSSEC trust anchor.
RUN mkdir -p /var/lib/unbound \
  && cp /usr/share/dns/root.key /var/lib/unbound/root.key \
  && chown -R unbound:unbound /var/lib/unbound

# Install Tailscale (official repo)
RUN set -eux; \
  curl -fsSL https://pkgs.tailscale.com/stable/debian/bookworm.noarmor.gpg -o /usr/share/keyrings/tailscale-archive-keyring.gpg; \
  curl -fsSL https://pkgs.tailscale.com/stable/debian/bookworm.tailscale-keyring.list -o /etc/apt/sources.list.d/tailscale.list; \
  apt-get update; \
  apt-get install -y --no-install-recommends tailscale; \
  rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy package manifests and lockfiles first for better caching
COPY package.json package-lock.json ./
COPY server/package.json server/package-lock.json ./server/

# Install exactly what the lockfiles pin, so the image contains the versions that CI tested
# and that the security scans check. The lockfiles list the native optional packages of every
# platform (e.g. @rollup/rollup-linux-arm64-gnu); npm ci picks the ones for the build platform.
# A lockfile-less `npm install` also broke on npm 10 once vitest 5 was published.
RUN npm ci --include=optional --no-audit --no-fund \
  && npm --prefix server ci --include=optional --no-audit --no-fund

# Copy sources
COPY . .

# Build UI + server, then drop what only the build needs: the runtime is
# `node /app/server/dist/index.js` (see supervisord.conf), which needs neither the
# dev dependencies (Vite, esbuild, Vitest, TypeScript) nor npm itself.
RUN npm run build \
  && npm --prefix server run build \
  && npm prune --omit=dev --no-audit --no-fund \
  && npm --prefix server prune --omit=dev --no-audit --no-fund \
  && npm cache clean --force \
  && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

# Unbound config
COPY docker/single/unbound.conf /etc/unbound/unbound.conf

# Supervisor config + entrypoint
COPY docker/single/supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY docker/single/tailscaled-wrapper.sh /usr/local/bin/tailscaled-wrapper.sh
COPY docker/single/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh /usr/local/bin/tailscaled-wrapper.sh

# Data dirs
VOLUME ["/data"]

EXPOSE 53/udp 53/tcp 8080

ENV NODE_ENV=production \
    HOST=0.0.0.0 \
    PORT=8080 \
    DNS_HOST=0.0.0.0 \
    DNS_PORT=53 \
    ENABLE_DNS=true \
    UPSTREAM_DNS=127.0.0.1:5335 \
  FRONTEND_ORIGIN=http://localhost:8080 \
  SENTINEL_VERSION=$SENTINEL_VERSION

CMD ["/entrypoint.sh"]
