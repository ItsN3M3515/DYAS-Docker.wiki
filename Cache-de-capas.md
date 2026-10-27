# Caché de capas

## Paso 4: cambio en el código

Se cambió `Hello` por `Hola` en `app.py` y se reconstruyó la imagen:

```text
$ docker build --progress=plain -t friendlyhello .
#6 [2/6] WORKDIR /app
#6 CACHED
#7 [3/6] COPY requirements.txt .
#7 CACHED
#8 [4/6] RUN pip install --no-cache-dir -r requirements.txt
#8 CACHED
#9 [5/6] COPY . .
#10 [6/6] RUN useradd --system --no-create-home app
```

Solo se rehacen las capas desde `COPY . .`. La capa de dependencias se reutiliza porque `requirements.txt` no cambió.

## Pregunta de discusión: ¿y si `COPY . .` va antes de `pip install`?

Se construyó una variante del Dockerfile con el orden invertido:

```dockerfile
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
```

Con ambas imágenes ya construidas una vez, se hizo un cambio en `app.py` y se midió la reconstrucción. Se repitió 3 veces:

| Ronda | Orden correcto (dependencias primero) | Orden incorrecto (`COPY . .` primero) |
|---|---|---|
| 1 | 0,92 s | 7,22 s |
| 2 | 0,87 s | 8,22 s |
| 3 | 0,84 s | 6,50 s |
| **Promedio** | **0,88 s** | **7,31 s** |

Con el orden incorrecto, la reconstrucción es **unas 8 veces más lenta**.

## Por qué pasa

Docker reutiliza una capa solo si la instrucción y sus archivos de entrada no cambiaron, **y todas las capas anteriores también se reutilizaron**. `COPY . .` incluye `app.py`, así que cualquier cambio en el código invalida esa capa y todas las siguientes. Si `pip install` va después, Flask, Redis y gunicorn se descargan e instalan de nuevo en cada cambio de código.

La regla es poner primero lo que cambia poco (dependencias) y al final lo que cambia mucho (código). En el proyecto se aplica igual: `COPY package.json package-lock.json` y `npm ci` van antes de `COPY src`.
