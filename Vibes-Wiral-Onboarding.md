# Local Development with Docker

This guide explains how to run the app in **development** using Docker and Docker Compose.

> Uses Compose V2 syntax (`docker compose`). If you have the legacy CLI, replace with `docker-compose`.

---

## Prerequisites for /Vibes-Wiral/
- Docker Engine & Docker Compose V2 installed
- Docker desktop and allowed wsl integration (recommended)
- Wsl 2 ubuntu 22.04-24.04 (recommended for windows)
- Ports available locally (or adjust in compose):
  - Rails (Puma): **3000**
  - Vite dev server: **3036**
  - Postgres: **5433 → 5432 (container)**
  - Redis: **6379**
  - Mailhog UI/SMTP: **8025 / 1025**
---
## 1) Clone the repository
``` 
git clone https://github.com/Subashmaniwiral6/Vibes-Wiral.git

- Make sure to get access to git repo
```
## 2) Environment file
Create **`.env`** in the repo root (only for dev). 

⚠️ **Security Warning**: Never commit the `.env` file or expose real secrets in documentation.

Example:

```
.env:
RAILS_ENV=development
NODE_ENV=development
INSTALLATION_ENV=docker

INSTALLATION_NAME=Wiral-dev
BRAND_NAME=Wiral-dev
ENABLE_ACCOUNT_SIGNUP=true

# Rails secret key
SECRET_KEY_BASE=your_secret_key

# # PostgreSQL
POSTGRES_HOST=postgres
POSTGRES_DATABASE=chatwoot_development
POSTGRES_PORT=5432
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=postgres

# Redis
REDIS_URL=redis://redis:6379


# # Web server
FRONTEND_URL=your_ngrok_url # example: https://your-app-name.ngrok-free.app
BACKEND_URL=http://localhost:3000
INSTALLATION_URL=http://localhost:3000
```

---
## 3) Build docker image:
Ensure your **`Dockerfile`** includes only for development. You may copy the following:
```
# pre-build stage
FROM node:23-alpine AS node
FROM ruby:3.4.4-alpine3.21 AS pre-builder

ARG NODE_VERSION="23.7.0"
ARG PNPM_VERSION="10.2.0"
ENV NODE_VERSION=${NODE_VERSION}
ENV PNPM_VERSION=${PNPM_VERSION}

# ARG default to production settings
# For development docker-compose file overrides ARGS
ARG BUNDLE_WITHOUT="development:test"
ENV BUNDLE_WITHOUT ${BUNDLE_WITHOUT}
ENV BUNDLER_VERSION=2.5.11

ARG RAILS_SERVE_STATIC_FILES=true
ENV RAILS_SERVE_STATIC_FILES ${RAILS_SERVE_STATIC_FILES}

ARG RAILS_ENV=development
ENV RAILS_ENV ${RAILS_ENV}

ARG NODE_OPTIONS="--max-old-space-size=4096 --openssl-legacy-provider"
ENV NODE_OPTIONS ${NODE_OPTIONS}

ENV BUNDLE_PATH="/gems"
RUN mkdir -p /gems

RUN apk update && apk add --no-cache \
  openssl \
  tar \
  build-base \
  tzdata \
  postgresql-dev \
  postgresql-client \
  git \
  curl \
  xz \
  && mkdir -p /var/app \
  && gem install bundler

COPY --from=node /usr/local/bin/node /usr/local/bin/
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
  && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

RUN npm install -g pnpm@${PNPM_VERSION}

RUN echo 'export PNPM_HOME="/root/.local/share/pnpm"' >> /root/.shrc \
  && echo 'export PATH="$PNPM_HOME:$PATH"' >> /root/.shrc \
  && export PNPM_HOME="/root/.local/share/pnpm" \
  && export PATH="$PNPM_HOME:$PATH" \
  && pnpm --version

# Persist the environment variables in Docker
ENV PNPM_HOME="/root/.local/share/pnpm"
ENV PATH="$PNPM_HOME:$PATH"

WORKDIR /app

COPY Gemfile Gemfile.lock ./

# natively compile grpc and protobuf to support alpine musl (dialogflow-docker workflow)
# https://github.com/googleapis/google-cloud-ruby/issues/13306
# adding xz as nokogiri was failing to build libxml
# https://github.com/chatwoot/chatwoot/issues/4045
# >>> CHANGED: add linux-headers, libffi-dev, pkgconf, openssl-dev, vips-dev <<<
RUN apk update && apk add --no-cache \
  build-base musl ruby-full ruby-dev gcc make musl-dev g++ \
  linux-headers \
  libffi-dev pkgconf \
  openssl openssl-dev \
  postgresql-dev \
  xz \
  vips vips-dev
RUN bundle config set --local force_ruby_platform true

# Do not install development or test gems in production
# Install gems only when building production; dev installs happen at container start (rails.sh)
RUN if [ "$RAILS_ENV" = "production" ]; then \
      bundle config set without 'development test' && \
      bundle install -j 4 -r 3 ; \
    else \
      echo "Skipping bundle install at build time for development"; \
    fi

COPY package.json pnpm-lock.yaml ./
RUN if [ "$RAILS_ENV" = "production" ]; then \
      pnpm i --frozen-lockfile ; \
    else \
      echo "Skipping pnpm install at build time for development (vite.sh will install)"; \
    fi

COPY . /app

# creating a log directory so that image wont fail when RAILS_LOG_TO_STDOUT is false
# https://github.com/chatwoot/chatwoot/issues/701
RUN mkdir -p /app/log

# generate production assets if production environment
RUN if [ "$RAILS_ENV" = "production" ]; then \
  SECRET_KEY_BASE=precompile_placeholder RAILS_LOG_TO_STDOUT=enabled bundle exec rake assets:precompile \
  && rm -rf spec node_modules tmp/cache; \
  fi

# Generate .git_sha file with current commit hash
RUN git rev-parse HEAD > /app/.git_sha

# Remove unnecessary files (guard for dev where /gems may not exist)
RUN if [ -d /gems/ruby/3.4.0 ]; then \
      rm -rf /gems/ruby/3.4.0/cache/*.gem && \
      find /gems/ruby/3.4.0/gems -type f \( -name '*.c' -o -name '*.o' \) -delete; \
    fi \
 && rm -rf .git .gitignore

# final build stage
FROM ruby:3.4.4-alpine3.21

ARG NODE_VERSION="23.7.0"
ARG PNPM_VERSION="10.2.0"
ENV NODE_VERSION=${NODE_VERSION}
ENV PNPM_VERSION=${PNPM_VERSION}

ARG BUNDLE_WITHOUT="development:test"
ENV BUNDLE_WITHOUT ${BUNDLE_WITHOUT}
ENV BUNDLER_VERSION=2.5.11

ARG EXECJS_RUNTIME="Disabled"
ENV EXECJS_RUNTIME ${EXECJS_RUNTIME}

ARG RAILS_SERVE_STATIC_FILES=true
ENV RAILS_SERVE_STATIC_FILES ${RAILS_SERVE_STATIC_FILES}

ARG BUNDLE_FORCE_RUBY_PLATFORM=1
ENV BUNDLE_FORCE_RUBY_PLATFORM ${BUNDLE_FORCE_RUBY_PLATFORM}

ARG RAILS_ENV=development
ENV RAILS_ENV ${RAILS_ENV}
ENV BUNDLE_PATH="/gems"
RUN mkdir -p /gems
# >>> CHANGED: add linux-headers, libffi-dev, pkgconf, openssl-dev, postgresql-dev, vips-dev, curl-dev <<<
RUN apk update && apk add --no-cache \
  build-base linux-headers \
  libffi-dev pkgconf \
  openssl openssl-dev \
  postgresql-client postgresql-dev \
  vips vips-dev \
  curl-dev \
  tzdata \
  git \
  imagemagick \
  && gem install bundler

COPY --from=node /usr/local/bin/node /usr/local/bin/
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules

RUN if [ "$RAILS_ENV" != "production" ]; then \
  apk add --no-cache curl \
  && ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
  && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
  && npm install -g pnpm@${PNPM_VERSION} \
  && pnpm --version; \
  fi

COPY --from=pre-builder /gems/ /gems/
COPY --from=pre-builder /app /app

# Copy .git_sha file from pre-builder stage
COPY --from=pre-builder /app/.git_sha /app/.git_sha

WORKDIR /app

EXPOSE 3000
```

---

 Build the image from the repo root:

```bash
cd ~/wiral/Vibes-Wiral   # not under /mnt/c/...
docker build \
  -f docker/Dockerfile \
  -t chatwoot:development \
  --build-arg BUNDLE_WITHOUT="" \
  --build-arg EXECJS_RUNTIME=Node \
  --build-arg RAILS_ENV=development \
  --build-arg RAILS_SERVE_STATIC_FILES=false \
  .


```
This builds the base app image and the service images (rails, vite, sidekiq).

---

## 4) Build dependencies from `docker-compose.yaml`:

make sure your `docker-comopose.yaml` is set for local development.

```

services:
  base: &base
    build:
      context: .
      dockerfile: ./docker/Dockerfile
      args:
        BUNDLE_WITHOUT: ""
        EXECJS_RUNTIME: "Node"
        RAILS_ENV: "development"
        RAILS_SERVE_STATIC_FILES: "false"
    tty: true
    stdin_open: true
    # Tag the built base image locally so other Dockerfiles using FROM chatwoot:development
    # will use this image instead of trying to pull from Docker Hub.
    image: chatwoot:development
    env_file: .env
    extra_hosts:
      - "host.docker.internal:host-gateway"

  rails:
    <<: *base
    build:
      context: .
      dockerfile: ./docker/dockerfiles/rails.Dockerfile
    image: chatwoot-rails:development
    volumes:
      - ./:/app:delegated
      - node_modules:/app/node_modules
      - packs:/app/public/packs
      - cache:/app/tmp/cache
      - bundle:/gems
    depends_on:
      - postgres
      - redis
      - vite
      - mailhog
      - sidekiq
    ports:
      - 3000:3000
    environment:
      BUNDLE_WITHOUT: ""
      NODE_ENV: development
      RAILS_ENV: development
    entrypoint: docker/entrypoints/rails.sh
    command: ["bundle", "exec", "rails", "s", "-p", "3000", "-b", "0.0.0.0"]

  sidekiq:
    <<: *base
    image: chatwoot-rails:development
    volumes:
      - ./:/app:delegated
      - node_modules:/app/node_modules
      - packs:/app/public/packs
      - cache:/app/tmp/cache
      - bundle:/gems
    depends_on:
      - postgres
      - redis
      - mailhog
    environment:
      BUNDLE_WITHOUT: ""
      NODE_ENV: development
      RAILS_ENV: development
    entrypoint: docker/entrypoints/rails.sh
    command: ["bundle", "exec", "sidekiq", "-C", "config/sidekiq.yml"]

  vite:
    <<: *base
    build:
      context: .
      dockerfile: ./docker/dockerfiles/vite.Dockerfile
    image: chatwoot-vite:development
    volumes:
      - ./:/app:delegated
      - node_modules:/app/node_modules
      - packs:/app/public/packs
      - cache:/app/tmp/cache
      - bundle:/gems
    ports:
      - "3036:3036"
    environment:
      VITE_DEV_SERVER_HOST: 0.0.0.0
      NODE_ENV: development
      RAILS_ENV: development
    entrypoint: docker/entrypoints/vite.sh
    command: bin/vite dev

  postgres:
    image: pgvector/pgvector:pg16
    restart: always
    ports:
      - '5433:5432'
    volumes:
      - postgres:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: chatwoot_development
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres

  redis:
    image: redis:alpine
    restart: always
    command: ["redis-server"] # No password for local dev
    volumes:
      - redis:/data 
    ports:
      - '6379:6379'

  mailhog:
    image: mailhog/mailhog
    ports:
      - 1025:1025
      - 8025:8025

volumes:
  postgres:
  redis:
  packs:
  node_modules:
  cache:
  bundle:
  ```

```bash
docker compose -f docker-compose.yaml up -d --build
```
```bash
docker compose up -d postgres redis mailhog
```

Check readiness:

```bash
docker compose logs -f postgres
```

You want to see: `database system is ready to accept connections`.

---

## 5) Start Vite & Rails
Start the dev servers:

```bash
docker compose up -d vite
# then
docker compose up -d rails sidekiq
```

Tail logs:

```bash
docker compose logs -f rails
```

Expected:
```
=> Booting Puma
=> Rails x.y application starting in development
* Listening on tcp://0.0.0.0:3000
```

Open:
- Rails: http://localhost:3000
- Vite:  http://localhost:3036
- Mailhog UI: http://localhost:8025

---

## 6) Create / migrate / seed the DB
Run one-off Rails tasks inside the **rails** container. Use `sh` (Alpine images don’t have `bash`).

```bash
# Prepare (create + migrate)
docker compose exec rails sh -lc 'bundle exec rails db:prepare'

# Optional: seed
docker compose exec rails sh -lc 'bundle exec rails db:seed'
```

If you ever need to reset:

```bash
docker compose exec rails sh -lc 'bundle exec rails db:drop db:create db:migrate db:seed'
```

---

## 7) Common one-off commands
```bash
# Rails console
docker compose exec rails sh -lc 'bundle exec rails c'

# Run a specific rake task
docker compose exec rails sh -lc 'bundle exec rake <task>'

# Tail logs (Rails, Vite, Sidekiq)
docker compose logs -f rails
docker compose logs -f vite
docker compose logs -f sidekiq
```

---

## 8) First-time gotchas (fixes)

### A) Git “dubious ownership” inside containers
If you see:
```
fatal: detected dubious ownership in repository at '/app'
```
Run (once per container that touches the repo):
```bash
docker compose exec rails   sh -lc 'git config --global --add safe.directory /app'
docker compose exec sidekiq sh -lc 'git config --global --add safe.directory /app' || true
docker compose exec vite    sh -lc 'git config --global --add safe.directory /app' || true
```
Add the same line to entrypoints for a permanent fix.

### B) Rails exits with `listen is not part of the bundle`
Two options (pick one):

Then inside the container:
```bash
docker compose exec rails sh -lc 'bundle install && rm -rf tmp/cache/bootsnap'
docker compose restart rails
```

**Option 2 — Disable evented watcher**
```ruby
# config/environments/development.rb
# require "active_support/evented_file_update_checker" # (comment out if present)
config.file_watcher = ActiveSupport::FileUpdateChecker
```
Then restart Rails.

### C) No `bash` in Alpine
Use `sh -lc` instead of `bash -lc` in `exec` commands.

### D) Port already allocated (e.g. Redis 6379)
Stop the host service or remove the `ports:` mapping for that service in compose. The containers can still talk over the internal network.

### E) Clear Bootsnap cache after dependency or config changes
```bash
docker compose exec rails sh -lc 'rm -rf tmp/cache/bootsnap'
```

---

## 9) Stopping, cleaning, rebuilding
```bash
# Stop containers (keep volumes)
docker compose down

# Remove everything including volumes (DB will be wiped)
docker compose down -v

# Reclaim space (caution nukes everything)
docker system prune -af && docker volume prune -f

# Rebuild
docker compose build rails && docker compose up -d rails
```

---

## 10) Troubleshooting checklist
- `curl -I http://localhost:3000` should return `200/302` once Rails is up.
- `docker compose logs rails` shows the last error if the server exits.
- Ensure `.env` is loaded (compose `env_file: .env` or equivalent).
- Verify Postgres/Redis are reachable by service name: `postgres`, `redis`.
- If Vite can’t proxy assets, ensure the dev server is at `0.0.0.0:3036` and that Rails dev config points to it.

---

## 11) Get inboxes running

When you have everything setup and ready refer to [chatwoot's documention](https://developers.chatwoot.com/self-hosted/configuration/features/integrations/facebook-channel-setup) or the following youtube video ["How to integrate Instagram Natively into Chatwoot."](https://youtu.be/07mVENS2I40) to unlock meta inboxes in wiral .



