# Laboratorio 1 — Contenedores y balanceo de carga

Proyecto del Laboratorio #1 de **Sistemas Operativos II**, realizado en Ubuntu mediante WSL y Docker Desktop.

Se desplegó la siguiente arquitectura:

```text
Cliente → HAProxy → web1 / web2 → MariaDB
```

- **HAProxy:** recibe las solicitudes HTTP y las distribuye entre los dos servidores web.
- **web1 y web2:** contenedores Apache con PHP.
- **MariaDB:** almacena los datos consultados por PHP.
- **Docker Compose:** construye y administra todos los servicios.

## Estructura del proyecto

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
    └── capturas del laboratorio
```

Las imágenes utilizadas como evidencia se encuentran en:

```text
proyecto/evidencia
```

## Archivos modificados

### `docker-compose.yml`

Se realizaron los siguientes cambios:

- Se habilitó el montaje de `init-db.sql` dentro del contenedor MariaDB.
- Se agregó un `healthcheck` para esperar a que MariaDB estuviera lista.
- Se configuró que `web1` y `web2` dependieran del estado saludable de MariaDB.
- Se dejó HAProxy como único punto de entrada por el puerto `80`.
- Los archivos montados se configuraron como solo lectura mediante `:ro`.

Se conservó una copia del archivo original en:

```text
docker-compose.original.yml
```

### `init-db.sql`

El archivo original creaba una tabla llamada `mensajes`, pero los archivos PHP consultaban la tabla `usuarios`. Se modificó el script para crear `usuarios` e insertar datos de prueba.

Se conservó una copia del archivo original en:

```text
init-db.original.sql
```

### Archivos revisados sin modificación

- `haproxy/haproxy.cfg`: configura el balanceo `roundrobin` entre `web1` y `web2`.
- `web1/Dockerfile` y `web2/Dockerfile`: construyen las imágenes PHP con Apache y las extensiones PDO.
- `web1/index.php` y `web2/index.php`: consultan la tabla `usuarios` y muestran la dirección IP del servidor que respondió.

## Comandos utilizados

Todos los comandos se ejecutaron desde Ubuntu en WSL.

### 1. Preparación del entorno

```bash
sudo apt update
sudo apt install -y unzip tree curl

docker --version
docker compose version
docker info
docker run --rm hello-world
```

### 2. Creación y preparación del proyecto

```bash
mkdir -p ~/laboratorios/lab1-contenedores
cd ~/laboratorios/lab1-contenedores

unzip grafana.zip
cd grafana/proyecto

tree
pwd
```

### 3. Copias de seguridad y edición

```bash
cp docker-compose.yml docker-compose.original.yml
cp init-db.sql init-db.original.sql

nano docker-compose.yml
nano init-db.sql
```

### 4. Validación y despliegue

```bash
docker compose config
docker compose config --services

sudo ss -ltnp | grep ':80 '

docker compose down -v --remove-orphans
docker compose up --build -d

docker compose ps
docker ps
docker ps -a
```

### 5. Revisión de logs

```bash
docker compose logs
docker compose logs mariadb
docker compose logs web1
docker compose logs web2
docker compose logs haproxy
docker compose logs -f

docker logs --tail 50 web2
```

Para salir de los logs en tiempo real se utilizó `Ctrl + C`.

### 6. Pruebas HTTP y balanceo de carga

Prueba individual:

```bash
curl http://localhost:80
```

En caso de utilizar el puerto `90`:

```bash
curl http://localhost:90
```

Variable utilizada para evitar repetir el puerto:

```bash
PORT=80
```

O, si se configuró el puerto alternativo:

```bash
PORT=90
```

Varias llamadas para comprobar que HAProxy alternaba entre `web1` y `web2`:

```bash
for i in {1..8}; do
    curl -s "http://localhost:$PORT" |
    grep -oE 'SERVER_ADDR: [0-9.]+'
done
```

Comprobación de las direcciones IP internas de los servidores:

```bash
docker inspect \
  -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  web1 web2
```

### 7. Pruebas de MariaDB

Consultar la tabla `usuarios`:

```bash
docker compose exec mariadb \
  mariadb -uusuario -ppassword mi_base_de_datos \
  -e "SELECT * FROM usuarios;"
```

Abrir MariaDB de forma interactiva:

```bash
docker compose exec mariadb \
  mariadb -uusuario -ppassword mi_base_de_datos
```

Consultas utilizadas dentro de MariaDB:

```sql
SHOW TABLES;
SELECT * FROM usuarios;
exit;
```

### 8. Red y resolución DNS interna

```bash
docker network ls
docker network ls --filter name=webnet
docker network inspect proyecto_webnet

docker compose exec web1 getent hosts mariadb
docker compose exec haproxy getent hosts web1
docker compose exec haproxy getent hosts web2
```

También se utilizó una forma dinámica para obtener el nombre de la red:

```bash
NETWORK_NAME=$(docker network ls \
  --filter name=webnet \
  --format '{{.Name}}' |
  head -n 1)

docker network inspect "$NETWORK_NAME"
```

### 9. Comandos dentro de los contenedores

Abrir una terminal dentro de `web1`:

```bash
docker compose exec web1 bash
```

Comandos ejecutados dentro del contenedor:

```bash
php -v
apache2 -v
ls -la /var/www/html
cat /var/www/html/index.php
getent hosts mariadb
exit
```

Ejecución directa sin abrir una terminal:

```bash
docker compose exec web1 php -v
docker compose exec web1 ls -la /var/www/html
```

### 10. Revisión de montajes

Configuración de HAProxy montada dentro del contenedor:

```bash
docker compose exec haproxy \
  sh -c 'ls -l /usr/local/etc/haproxy && cat /usr/local/etc/haproxy/haproxy.cfg'
```

Montajes de HAProxy:

```bash
docker inspect haproxy \
  --format '{{range .Mounts}}{{println .Source "->" .Destination "modo:" .Mode}}{{end}}'
```

Montajes de MariaDB:

```bash
docker inspect mariadb \
  --format '{{range .Mounts}}{{println .Source "->" .Destination "modo:" .Mode}}{{end}}'
```

### 11. Prueba de tolerancia a fallos

Detener `web2`:

```bash
docker stop web2
sleep 3
```

Comprobar que todas las solicitudes fueran atendidas por `web1`:

```bash
for i in {1..5}; do
    curl -s "http://localhost:$PORT" |
    grep -oE 'SERVER_ADDR: [0-9.]+'
done
```

Iniciar nuevamente `web2`:

```bash
docker start web2
sleep 3
```

Comprobar que el balanceo se restauró:

```bash
for i in {1..8}; do
    curl -s "http://localhost:$PORT" |
    grep -oE 'SERVER_ADDR: [0-9.]+'
done
```

### 12. Administración y diagnóstico

```bash
docker inspect haproxy
docker port haproxy

docker top web1
docker top mariadb

docker stats
docker stats --no-stream

docker compose restart haproxy

docker pause web1
docker unpause web1
```

Validación de la configuración de HAProxy:

```bash
docker compose exec haproxy \
  haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg
```

### 13. Reconstrucción y eliminación del entorno

```bash
docker compose build web1 web2
docker compose up -d
docker compose up --build -d

docker compose down
docker compose down -v
```

### 14. Copia de las evidencias desde Windows hacia WSL

```bash
mkdir -p /home/lenovo_t480/laboratorios/lab1-contenedores/grafana/proyecto/evidencia

cp -v \
"/mnt/c/Users/Lenovo/OneDrive - Universidad Latina/Documents/C2-2026/sistemas_operativos_II/entregables/lab1_JosephGray/evidencia/"* \
"/home/lenovo_t480/laboratorios/lab1-contenedores/grafana/proyecto/evidencia/"
```

Verificación final de la estructura:

```bash
cd /home/lenovo_t480/laboratorios/lab1-contenedores/grafana/proyecto
tree
```

## Resultado

El laboratorio permitió comprobar la construcción y administración de contenedores con Docker Compose, la comunicación entre PHP y MariaDB, la resolución DNS interna de Docker, el montaje de archivos del host y el balanceo de carga y tolerancia a fallos mediante HAProxy.
