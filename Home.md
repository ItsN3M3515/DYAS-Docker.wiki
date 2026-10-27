# Taller de Docker

**Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana (2026)

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Amy Nossa | amynora@unisabana.edu.co |
| Simon Martinez | simonmaga@unisabana.edu.co |
| Maria Jose Almanza | mariaalmca@unisabana.edu.co |
| Pablo Tamayo | pablotago@unisabana.edu.co |

## Propósito

Aprender a construir imágenes propias con buenas prácticas, componer aplicaciones de varios servicios con Docker Compose, balancear la carga entre réplicas con Traefik y publicar imágenes en un registro. Al final se aplicó lo aprendido al proyecto del equipo, **AsisTec** (sistema de soporte técnico en aulas).

## Repositorios

| Qué | Dónde |
|---|---|
| Solución del taller (Partes 1 a 3) | [ItsN3M3515/DYAS-Docker](https://github.com/ItsN3M3515/DYAS-Docker): carpetas `hello-world/` y `friendlyhello/` |
| Proyecto del equipo (Parte 4) | [amyjeanine/soporte-tecnico-corte2](https://github.com/amyjeanine/soporte-tecnico-corte2): `backend/Dockerfile` y `docker-compose.yml` |
| Imagen publicada | [itsn3m3515/friendlyhello](https://hub.docker.com/r/itsn3m3515/friendlyhello) en Docker Hub |

## Entorno

Docker Engine 29.9.2 sobre Linux (CachyOS), Docker Compose 5.6.0 y Buildx 0.38.1.

## Contenido

1. [Imágenes](Imagenes)
2. [Caché de capas](Cache-de-capas)
3. [Compose](Compose)
4. [Balanceo de carga](Balanceo-de-carga)
5. [Registro](Registro)
6. [Proyecto](Proyecto)
7. [Seguridad de la imagen](Seguridad)
8. [Reflexión final](Reflexion)
