# app

Repo que integra bUkS: cada microservicio, el frontend y el gateway son submódulos, y el `compose.yaml` levanta la aplicación completa en local.

## Levantar bUkS en local

Requisitos: Docker con Compose v2.

1. Clonar con los submódulos:

   ```bash
   git clone --recurse-submodules https://github.com/fis-library/app
   ```

   Si ya lo tenías clonado: `git submodule update --init --recursive`.

2. Crear el `.env` y poner un usuario y una contraseña para el MongoDB local:

   ```bash
   cp .env.example .env
   ```

   Mejor elegir una contraseña sin caracteres especiales (`@ : / ? # %`), ya que va dentro de la `MONGODB_URI`.

3. Levantarlo:

   ```bash
   docker compose up -d
   ```

4. Cargar los libros iniciales en Catálogo (solo la primera vez):

   ```bash
   docker compose exec catalogue python manage.py seed_catalogue
   ```

   Sin este paso el catálogo está vacío. Se puede repetir: solo añade los libros que faltan.

Todo se usa a través del gateway, en `http://localhost:8080/api/v1/<micro>/...`. Por ejemplo: `http://localhost:8080/api/v1/buddy-reads/health`.

| Servicio  | Qué es                                                 | Puerto en tu máquina |
| --------- | ------------------------------------------------------ | -------------------- |
| `gateway` | Envoy con el `envoy.yaml` del submódulo `gateway`      | 8080                 |
| `mongo`   | Un MongoDB para todos, con una base de datos por micro | —                    |
| `<micro>` | La imagen de cada micro publicada en GHCR              | —                    |

Si un micro no está levantado, su ruta devuelve `503` y el resto siguen funcionando.

Para pararlo: `docker compose down`. Con `-v` borra también los datos de MongoDB y la clave con la que Auth firma los tokens en local.

## Probar tu código sin publicar la imagen

`compose.build.yaml` construye los micros desde el código de los submódulos en vez de descargar la imagen:

```bash
docker compose -f compose.yaml -f compose.build.yaml up -d --build
```

La imagen construida se llama `buks/<micro>:local`, así que no pisa la de GHCR: un `docker compose up` normal vuelve a usar la publicada.

## Cambiar valores sin tocar el compose

Las variables del compose escritas como `${VAR:-valor}` tienen un valor por defecto para local y se pueden cambiar en tu `.env`. Por ejemplo:

```bash
GATEWAY_PORT=9090         # si el 8080 está ocupado
DJANGO_DEBUG=1
BUDDY_READS_TAG=develop   # usar la imagen de develop en vez de la de main
```

Los valores del compose son solo para local. En producción, las variables salen de los secretos del despliegue: ver [`fis-library/cd`](https://github.com/fis-library/cd/blob/main/config/secrets.md).

## Añadir tu micro

La primera vez que el CI de tu micro publique su imagen:

1. Haz pública la imagen: ver [cómo](https://github.com/fis-library/cd#haced-pública-la-imagen-de-vuestro-micro).
2. En `compose.yaml`, descomenta el bloque de tu micro y añade tus variables propias. No cambies el nombre del servicio, ya que es el que usa el gateway para encontrarte.
3. En `compose.build.yaml`, descomenta también tu micro.
4. Comprueba que responde: `curl http://localhost:8080/api/v1/<micro>/health`.

Tu micro tiene que seguir la [plantilla de Docker](https://github.com/fis-library/cd): puerto 8000, rutas bajo `/api/v1/<micro>/` y configuración por variables de entorno.
