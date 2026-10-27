# Docker Compose

## Paso 5: aplicación web con Redis

Archivo [`docker-compose.yaml`](https://github.com/ItsN3M3515/DYAS-Docker/blob/main/friendlyhello/docker-compose.yaml):

```yaml
services:
  web:
    build: .
    ports:
      - "4000:8000"
    depends_on:
      redis:
        condition: service_healthy
  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

### Orden de arranque

`web` espera a que Redis esté `healthy`, no solo a que su contenedor exista:

```text
$ docker compose up -d --build
 Container friendlyhello-redis-1 Started
 Container friendlyhello-redis-1 Waiting
 Container friendlyhello-redis-1 Healthy
 Container friendlyhello-web-1 Starting
 Container friendlyhello-web-1 Started
```

### Servicios y contador

```text
$ docker compose ps
NAME                    IMAGE               STATUS                   PORTS
friendlyhello-redis-1   redis:8.8           Up 8 seconds (healthy)   6379/tcp
friendlyhello-web-1     friendlyhello-web   Up 2 seconds (healthy)   0.0.0.0:4000->8000/tcp

$ for i in 1 2 3 4; do curl -s localhost:4000; done
Visits: 1
Visits: 2
Visits: 3
Visits: 4
```

### Persistencia

Los datos de Redis quedan en `friendlyhello/data/` del equipo. Tras `docker compose down` y volver a levantar la aplicación (ya con Traefik), el contador siguió en 5, 6, 7… en lugar de reiniciar en 1.

La carpeta `data/` está excluida del repositorio con `.gitignore` y de la imagen con `.dockerignore`.
