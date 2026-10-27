# Seguridad de la imagen

Se escaneó la imagen del backend de AsisTec con [Trivy](https://trivy.dev/) 0.76.0, filtrando severidad HIGH y CRITICAL:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.76.0 \
  image --severity HIGH,CRITICAL asistec-backend:dev
```

## Primer escaneo: 83 hallazgos

| Dónde | CRITICAL | HIGH | Con parche |
|---|---|---|---|
| Sistema base (Debian 12) | 4 | 64 | 11 |
| Paquetes Node | 1 | 14 | 14 |

Al revisar la ruta de cada paquete Node:

- **Solo 1 estaba en la aplicación:** `body-parser@1.20.8`, dependencia de Express ([GHSA-27r3-jxmh-p828](https://github.com/advisories/GHSA-27r3-jxmh-p828), denegación de servicio).
- **Los otros 14 eran del propio npm** que trae la imagen oficial de Node (`/usr/local/lib/node_modules/npm`): `tar`, `brace-expansion`, `sigstore`, `pacote`… El contenedor nunca usa npm, porque arranca con `node` directo.

## Correcciones

| Cambio | Efecto |
|---|---|
| `npm audit fix --package-lock-only`: `body-parser` 1.20.8 → 1.20.9 | Corrige la única vulnerabilidad de la aplicación. `package.json` no cambia: la versión nueva está dentro del rango `^4.22.3` de Express |
| Eliminar npm, npx y corepack de la imagen final | Se van los 14 hallazgos de npm. Es el mismo principio del *multi-stage*: las herramientas de construcción no llegan a producción |
| `apt-get upgrade` en la imagen final | Aplica los parches de Debian publicados después de la imagen base |

También se probó cambiar la base a `node:22.22-trixie-slim` (Debian 13), pero tenía **97** hallazgos, así que se mantuvo bookworm.

## Resultado: 83 → 57

| Imagen | Debian | Node | Total | Con parche disponible |
|---|---|---|---|---|
| Original | 68 | 15 | 83 | 25 |
| Corregida | 57 | **0** | **57** | **0** |

Los 57 restantes **no tienen corrección publicada** por Debian. La mayoría están en `util-linux` y sus librerías (6 CVE en cada uno de 8 paquetes). El único CRITICAL que queda, `zlib1g` (CVE-2023-45853), está marcado por Debian como `will_not_fix`: afecta a `minizip`, que Node no usa.

`npm audit --omit=dev` después del cambio: **found 0 vulnerabilities**.

El cambio está en el pull request [amyjeanine/soporte-tecnico-corte2#1](https://github.com/amyjeanine/soporte-tecnico-corte2/pull/1). La imagen corregida sigue `healthy`, corre como `node` y conserva la base de datos.

## Costo del cambio

La imagen pasó de 340 MB a 361 MB por la capa de `apt-get upgrade`. Además, esa capa depende del día en que se construye: dos *builds* del mismo Dockerfile en fechas distintas pueden traer parches distintos. Se acepta a cambio de los parches de seguridad. La alternativa es actualizar la etiqueta de la imagen base cuando Node publique una con los parches incluidos.

## Lección

Usar una versión reciente del lenguaje y del framework no garantiza una imagen sin vulnerabilidades. En este caso la mayoría de los hallazgos estaba en lo que **traía la imagen base** (Debian y npm), no en el código del equipo. Por eso conviene escanear la imagen final y no solo las dependencias del `package.json`.
