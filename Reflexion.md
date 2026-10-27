# Reflexión final

## ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

La **imagen** es una plantilla de solo lectura formada por capas; el **contenedor** es un proceso en ejecución creado a partir de ella, con una capa de escritura propia encima. De una misma imagen salieron las 5 réplicas del Paso 6, cada una con su propio *hostname*.

La **capa de escritura** del contenedor desaparece cuando el contenedor se elimina. Un **volumen** vive fuera del contenedor. Lo comprobamos dos veces: en el Ejercicio 2 de la Parte 3 cambiamos la aplicación completa por la imagen de una compañera y el contador de visitas siguió desde el valor anterior, porque estaba en `./data`. En el proyecto, la base SQLite se conservó al reconstruir la imagen del backend porque está en el volumen `datos-soporte`.

## ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Docker reutiliza una capa solo si ni ella ni ninguna capa anterior cambió. Si `COPY . .` va antes de instalar dependencias, cualquier cambio en el código invalida también la instalación. En nuestra medición, reconstruir tras un cambio de código tomó **0,88 s** con las dependencias primero y **7,31 s** con el orden invertido: unas 8 veces más. En un proyecto con más dependencias, como el backend de AsisTec o una aplicación Maven, la diferencia es mayor, y se nota en cada ejecución del pipeline de CI.

## ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Las réplicas protegen contra la falla de **un proceso**: si un contenedor deja de responder, Traefik lo saca del balanceo y las otras 4 siguen atendiendo. Pero las 5 réplicas comparten la misma máquina, el mismo Docker, el mismo Traefik y el mismo Redis. Si se apaga la máquina, se cae Traefik o se cae Redis, falla todo el servicio. Para tener alta disponibilidad hay que repartir las réplicas en varios nodos con un orquestador como Kubernetes y eliminar los puntos únicos de falla (balanceador y base de datos replicados).

## ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

Si alguien compromete una aplicación que corre como **`root`**, tiene todos los permisos dentro del contenedor y más facilidad para escapar al anfitrión si existe una vulnerabilidad del kernel o una configuración insegura (por ejemplo, el `docker.sock` montado, como el de Traefik en el Paso 6). Por eso `friendlyhello` corre como `app` (uid 999) y el backend como `node` (uid 1000).

Las **herramientas de compilación** son superficie de ataque que no se necesita en producción: le dan al atacante con qué descargar y ejecutar código, y traen sus propias vulnerabilidades. Lo vimos en el proyecto: de los 15 hallazgos de Trivy en paquetes Node, **14 eran del npm que trae la imagen base**, no del código del equipo. Como el contenedor arranca con `node` directo, eliminamos npm de la imagen final y esos 14 hallazgos desaparecieron.

## Conexión con el proyecto

El taller nos dejó el backend de AsisTec listo para el Proyecto 3: un Dockerfile *multi-stage* verificado, un `docker-compose.yml` que levanta el sistema con un comando, secretos fuera del código y de la imagen, y una imagen escaneada con 0 vulnerabilidades corregibles. Lo que falta es construir y escanear la imagen automáticamente en un pipeline de CI (GitHub Actions) cada vez que pasen las pruebas.
