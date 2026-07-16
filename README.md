Laboratorio 1 — Contenedores y balanceo de carga

Este proyecto corresponde al Laboratorio #1 de **Sistemas Operativos II**. Se implementó una arquitectura con varios contenedores administrados mediante Docker Compose.

## Arquitectura

El entorno está compuesto por:

- **MariaDB:** base de datos del sistema.
- **web1 y web2:** servidores Apache con PHP.
- **HAProxy:** balanceador de carga que distribuye las solicitudes entre `web1` y `web2`.
- **Docker Compose:** encargado de construir y ejecutar todos los servicios.

Flujo general:

```text
Cliente → HAProxy → web1 / web2 → MariaDB
```

## Estructura principal

```text
proyecto/
├── docker-compose.yml
├── docker-compose.original.yml
├── init-db.sql
├── init-db.original.sql
├── haproxy/
│   └── haproxy.cfg
├── web1/
│   ├── Dockerfile
│   └── index.php
├── web2/
│   ├── Dockerfile
│   └── index.php
└── evidencia/
    └── imágenes del laboratorio
```

Las capturas y evidencias del trabajo realizado se encuentran en:

```text
proyecto/evidencia
```

## Cambios realizados

Se corrigió la inicialización de MariaDB para crear la tabla `usuarios`, utilizada por los archivos PHP. También se habilitó el montaje de `init-db.sql` y se agregó una comprobación de salud para esperar a que MariaDB estuviera lista antes de iniciar los servidores web.

## Ejecución

Desde la carpeta `proyecto`:

```bash
docker compose up --build -d
```

Comprobar el estado de los servicios:

```bash
docker compose ps
```

Probar la aplicación:

```bash
curl http://localhost:80
```

En caso de haber cambiado el puerto del host a `90`:

```bash
curl http://localhost:90
```

Detener y eliminar los contenedores:

```bash
docker compose down
```

## Resultado

El laboratorio permitió comprobar la comunicación entre contenedores, la conexión de PHP con MariaDB, la resolución DNS interna de Docker y el balanceo de solicitudes entre dos servidores web mediante HAProxy.
