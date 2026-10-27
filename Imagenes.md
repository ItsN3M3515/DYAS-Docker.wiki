# Imágenes

## Paso 1: primer Dockerfile (`hello-world/`)

```dockerfile
FROM busybox:1.37
COPY hello /
RUN cat /hello
```

Con `--progress=plain` se ve la salida del `RUN` durante la construcción:

```text
$ docker build --progress=plain -t helloapp:v1 .
#7 [3/3] RUN cat /hello
#7 0.125 hello
#8 naming to docker.io/library/helloapp:v1 done

$ docker images helloapp
IMAGE         ID             DISK USAGE   CONTENT SIZE
helloapp:v1   b02a54d8e2fa       6.69MB         2.22MB
```

## Pasos 2 y 3: la aplicación `friendlyhello`

Aplicación Flask que cuenta visitas en Redis. Archivos en [`friendlyhello/`](https://github.com/ItsN3M3515/DYAS-Docker/tree/main/friendlyhello).

### Dockerfile

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system --no-create-home app
USER app
ENV NAME=World
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

| Buena práctica | Cómo se aplica |
|---|---|
| Versiones fijas | Imagen base `python:3.14-slim`; `requirements.txt` con `Flask==3.1.3`, `redis==8.1.0` y `gunicorn==26.2.0` |
| Orden de capas | Primero `requirements.txt` y `pip install`, después el código (ver [Caché de capas](Cache-de-capas)) |
| `.dockerignore` | Excluye `data/`, los archivos de Compose, `.git` y `__pycache__/`: los datos de Redis nunca llegan a la imagen |
| Usuario sin privilegios | `USER app` (uid 999); por eso el puerto es 8000 y no 80 |
| `HEALTHCHECK` | Consulta `/health`, un endpoint propio que no depende de Redis |
| Servidor de producción | `gunicorn` con 2 *workers* en lugar del servidor de desarrollo de Flask |

### Verificación del Dockerfile

```text
$ docker build --check .
Check complete, no warnings found.
```

### Ejecución sin Redis

```text
$ docker run --rm -p 4000:8000 friendlyhello
$ curl localhost:4000
<h3>Hello World!</h3><b>Hostname:</b> 2659d7d6dc5b<br/><b>Visits:</b> <i>cannot connect to Redis, counter disabled</i>

$ docker ps
STATUS
Up 13 seconds (healthy)

$ docker exec <id> id
uid=999(app) gid=999(app) groups=999(app)
```

El contenedor queda `healthy` aunque no exista Redis, porque `/health` no lo consulta. El proceso corre como `app`, no como `root`.
