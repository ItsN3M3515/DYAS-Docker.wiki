# Registro (Docker Hub)

## Imagen publicada

**[itsn3m3515/friendlyhello](https://hub.docker.com/r/itsn3m3515/friendlyhello)**, con una etiqueta de versión y `latest`:

```text
$ docker build -t itsn3m3515/friendlyhello:0.1.0 -t itsn3m3515/friendlyhello:latest .
$ docker push itsn3m3515/friendlyhello:0.1.0
$ docker push itsn3m3515/friendlyhello:latest

$ docker buildx imagetools inspect itsn3m3515/friendlyhello:0.1.0
Digest:    sha256:b6314dcb6fe1b9dd810fcce26f21d2806a559bb1e3ea726d325bdeb94fd4af55
$ docker buildx imagetools inspect itsn3m3515/friendlyhello:latest
Digest:    sha256:b6314dcb6fe1b9dd810fcce26f21d2806a559bb1e3ea726d325bdeb94fd4af55
```

Las dos etiquetas apuntan al **mismo digest**: son la misma imagen con dos nombres. En la próxima versión, `latest` pasará a apuntar a `0.2.0` y `0.1.0` seguirá disponible sin cambios.

![Imagen en Docker Hub](imagenes/dockerhub-friendlyhello.png)

## Ejercicio 1: usar la imagen publicada

Archivo [`docker-compose.hub.yaml`](https://github.com/ItsN3M3515/DYAS-Docker/blob/main/friendlyhello/docker-compose.hub.yaml), con `image: itsn3m3515/friendlyhello:0.1.0` en lugar de `build: .`.

Para comprobar que la imagen viene del registro, se borró la copia local antes de levantar:

```text
$ docker rmi itsn3m3515/friendlyhello:0.1.0
$ docker compose -f docker-compose.hub.yaml up -d
 Image itsn3m3515/friendlyhello:0.1.0 Pulling
 Image itsn3m3515/friendlyhello:0.1.0 Pulled
 Container friendlyhello-redis-1 Healthy
 Container friendlyhello-web-1 Healthy

$ curl localhost:4000
<h3>Hola World!</h3><b>Hostname:</b> c55ad8ee0d61<br/><b>Visits:</b> 1
```

## Ejercicio 2: usar la imagen de un compañero

Archivo [`docker-compose.companero.yaml`](https://github.com/ItsN3M3515/DYAS-Docker/blob/main/friendlyhello/docker-compose.companero.yaml). La imagen se indica con la variable `COMPANERO_IMAGE`; si falta, Compose se detiene con un mensaje claro en lugar de arrancar con un valor vacío.

Se usó la imagen de Amy Nossa, [amyjean/friendlyhello](https://hub.docker.com/r/amyjean/friendlyhello):

```text
$ COMPANERO_IMAGE=amyjean/friendlyhello:0.1.0 docker compose -f docker-compose.companero.yaml up -d
 Image amyjean/friendlyhello:0.1.0 Pulled
 Container friendlyhello-redis-1 Healthy
 Container friendlyhello-web-1 Healthy

$ docker compose -f docker-compose.companero.yaml ps
NAME                    IMAGE                         STATUS
friendlyhello-redis-1   redis:8.8                     Up 8 seconds (healthy)
friendlyhello-web-1     amyjean/friendlyhello:0.1.0   Up 2 seconds (healthy)
```

![Imagen del compañero](imagenes/imagen-companero.png)

La página dice **"Hello World!"** (la imagen propia dice "Hola", por el cambio del Paso 4). El contador continúa desde el valor anterior porque los datos están en el volumen `./data` del equipo, no en la imagen: se cambió la aplicación completa y los datos se conservaron.
