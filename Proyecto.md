# Proyecto: AsisTec

El proyecto del equipo es **AsisTec**, un sistema de soporte técnico en aulas: [amyjeanine/soporte-tecnico-corte2](https://github.com/amyjeanine/soporte-tecnico-corte2).

> **Sobre el lenguaje.** La Parte 4 del taller usa Spring Boot, pero el backend de AsisTec está en **Node.js 22** (Express, arquitectura hexagonal, SQLite con el módulo `node:sqlite`). Se aplicaron los mismos principios del Dockerfile de Java: *multi-stage*, versión fija, usuario sin privilegios, `.dockerignore`, `HEALTHCHECK` y configuración por variables de entorno. Las opciones propias de la JVM (`-XX:MaxRAMPercentage`, Actuator) no aplican.

## Dockerfile *multi-stage* (`backend/Dockerfile`)

```dockerfile
# Etapa 1: instalar SOLO las dependencias de produccion
FROM node:22.22-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# Etapa 2: imagen final, solo con el runtime, las dependencias y el codigo
FROM node:22.22-bookworm-slim
ENV NODE_ENV=production \
    PORT=3000 \
    DB_PATH=/data/soporte.db
WORKDIR /app

# Parches de seguridad de Debian publicados despues de la imagen base
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && rm -rf /var/lib/apt/lists/*

RUN mkdir /data && chown node:node /data

# npm, npx y corepack solo hacen falta en la etapa 1
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src

USER node
EXPOSE 3000

HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=5 \
  CMD node -e "require('http').get('http://127.0.0.1:3000/api/salud',r=>process.exit(r.statusCode===200?0:1)).on('error',()=>process.exit(1))"

CMD ["node", "--disable-warning=ExperimentalWarning", "src/server.js"]
```

| Elemento | Explicación |
|---|---|
| `AS deps` / `COPY --from=deps` | La etapa 1 instala dependencias con `npm ci --omit=dev`; la imagen final solo recibe `node_modules`, `package.json` y `src`. Jest, ESLint y Supertest no llegan a producción |
| `COPY package*.json` antes de `COPY src` | La capa de dependencias se reutiliza mientras el `package-lock.json` no cambie |
| `--mount=type=cache` | Caché de BuildKit para las descargas de npm entre *builds* |
| `USER node` | La imagen oficial de Node ya trae este usuario sin privilegios |
| `HEALTHCHECK` con `node` | La imagen *slim* no trae `curl`, así que el chequeo usa el propio Node |
| `CMD ["node", …]` y no `npm start` | Las señales de Docker (`SIGTERM`) llegan directo al proceso y el contenedor se apaga limpio |
| `apt-get upgrade` y sin npm | Reducen las vulnerabilidades de la imagen (ver [Seguridad](Seguridad)) |

`backend/.dockerignore` excluye `node_modules/`, `data/`, `tests/`, `coverage/`, `.env` y `.env.*`, entre otros.

## Compose y variables de entorno

`docker-compose.yml` (raíz del proyecto) levanta el backend con la base SQLite en el volumen `datos-soporte`. `JWT_SECRET` es obligatoria: se toma del archivo `.env` (que está en `.gitignore`) y `.env.example` documenta las variables.

```yaml
JWT_SECRET: ${JWT_SECRET:?Defina JWT_SECRET (ver .env.example)}
```

Sin `.env`, Compose se detiene en lugar de arrancar con un secreto vacío:

```text
$ docker compose config
error while interpolating services.backend.environment.JWT_SECRET: required variable JWT_SECRET is missing a value: Defina JWT_SECRET (ver .env.example)
```

## Aplicación corriendo en un contenedor

```text
$ cp .env.example .env      # y se cambia JWT_SECRET por un valor aleatorio
$ docker build --check backend
Check complete, no warnings found.

$ docker compose up -d --build
 Container asistec-backend-1 Healthy

$ docker compose ps
NAME                IMAGE                 STATUS                   PORTS
asistec-backend-1   asistec-backend:dev   Up 5 seconds (healthy)   0.0.0.0:3000->3000/tcp

$ docker compose exec backend id
uid=1000(node) gid=1000(node) groups=1000(node)

$ docker compose exec backend sh -c 'ls /app; command -v npm || echo "npm: no existe"'
node_modules  package.json  src
npm: no existe
```

![Backend respondiendo /api/salud](imagenes/proyecto-salud.png)

La base de datos (`/data/soporte.db`, dueño `node`) se conservó al reconstruir la imagen, porque vive en el volumen y no en el contenedor.
