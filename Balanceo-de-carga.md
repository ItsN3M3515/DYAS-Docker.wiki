# Balanceo de carga con Traefik

## Paso 6: 5 réplicas detrás de Traefik

Archivo [`docker-compose.traefik.yaml`](https://github.com/ItsN3M3515/DYAS-Docker/blob/main/friendlyhello/docker-compose.traefik.yaml). El servicio `web` ya no publica puertos: solo Traefik (v3.7) recibe tráfico desde fuera y lee las etiquetas de los contenedores para saber a dónde enviarlo.

```text
$ docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
$ docker compose -f docker-compose.traefik.yaml ps
NAME                      STATUS                   PORTS
friendlyhello-redis-1     Up 8 seconds (healthy)   6379/tcp
friendlyhello-traefik-1   Up 8 seconds             0.0.0.0:4000->4000/tcp, 0.0.0.0:8080->8080/tcp
friendlyhello-web-1       Up 2 seconds (healthy)   8000/tcp
friendlyhello-web-2       Up 3 seconds (healthy)   8000/tcp
friendlyhello-web-3       Up 2 seconds (healthy)   8000/tcp
friendlyhello-web-4       Up 2 seconds (healthy)   8000/tcp
friendlyhello-web-5       Up 2 seconds (healthy)   8000/tcp
```

## Cada petición la atiende una réplica distinta

Al recargar http://localhost:4000 cambia el *hostname* y el contador sigue aumentando, porque todas las réplicas comparten el mismo Redis:

| Petición | Captura |
|---|---|
| Hostname `7f25e1d50fed`, visita 35 | ![Réplica 1](imagenes/balanceo-replica-1.png) |
| Hostname `94e2748254d1`, visita 36 | ![Réplica 2](imagenes/balanceo-replica-2.png) |
| Hostname `f80c9fe6ef90`, visita 37 | ![Réplica 3](imagenes/balanceo-replica-3.png) |

Los *hostnames* coinciden con los `CONTAINER ID` de las réplicas:

```text
$ docker ps --filter name=friendlyhello-web --format '{{.ID}} {{.Names}}'
7f25e1d50fed friendlyhello-web-2
94e2748254d1 friendlyhello-web-1
bb227e1d064e friendlyhello-web-5
f80c9fe6ef90 friendlyhello-web-4
9e9dbdf79437 friendlyhello-web-3
```

En 20 peticiones seguidas respondieron las **5 réplicas** distintas.

## Dashboard de Traefik

![Dashboard de Traefik](imagenes/traefik-dashboard.png)

La API del dashboard muestra los 5 servidores del servicio `web@docker`, uno por réplica, en la red interna de Compose (`172.18.0.4` a `172.18.0.8`, puerto 8000).

## Observaciones

- `http://127.0.0.1:4000` responde `404 page not found`: la regla del router es `Host(\`localhost\`)` y Traefik enruta por la cabecera `Host` de la petición, no por la IP.
- Traefik solo envía tráfico a réplicas `healthy`, por eso el `HEALTHCHECK` del Dockerfile es necesario.
- Las 5 réplicas están en la misma máquina: si esa máquina falla, fallan todas (ver [Reflexión](Reflexion)).
