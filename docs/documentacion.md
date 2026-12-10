# Documentación de despliegue de Odoo con Docker

Santiago González

## 1. Visión general y alcance

En esta práctica despliego un ERP (Odoo) en mi ordenador con Docker Compose. Odoo funciona en un contenedor y guarda sus datos en otro contenedor con PostgreSQL. Yo uso el navegador como cliente.

| Elemento | Detalle |
| --- | --- |
| ERP | Odoo 18.0 Community (imagen `odoo:18.0`) |
| Base de datos | PostgreSQL 16 (imagen `postgres:16-alpine`) |
| Herramienta auxiliar | pgAdmin 4 (imagen `dpage/pgadmin4:latest`) |

Es un entorno de desarrollo y pruebas en local. La arquitectura es cliente/servidor con contenedores: el navegador es el cliente, y Odoo y PostgreSQL son los servidores. Odoo Community tiene licencia LGPL-3 y PostgreSQL usa la licencia PostgreSQL.

[Información sacada de docker-compose.yml](../docker-compose.yml)

## 2. Prerrequisitos del sistema

### Equipo anfitrión

| Requisito | Mínimo recomendado | Mi equipo |
| --- | --- | --- |
| CPU | 2 núcleos | Intel Core i5-12500T de 12.ª gen. (6 núcleos / 12 hilos, 2,00 GHz), x64 |
| RAM | 4 GB | 16 GB (15,7 GB utilizables) |
| Disco libre | 10 GB | unos 422 GB libres (532 GB usados de 954 GB) |
| Sistema operativo | Windows 10/11 de 64 bits | Windows 11 26H2 de 64 bits |

### Software

| Componente | Versión |
| --- | --- |
| Docker Desktop | Docker 29.7.2 (build a7dcaa6) |
| Docker Compose | v5.3.1 |
| Git | 2.55.0.windows.4 |

Comandos para comprobarlo:

```text
docker --version
docker compose version
git --version
```

### Puertos libres

| Puerto | Servicio |
| --- | --- |
| 8069 | Web y API de Odoo |
| 8072 | Gevent de Odoo |
| 5432 | PostgreSQL |
| 5050 | pgAdmin |

## 3. Arquitectura y estructura del proyecto

### Servicios

| Servicio | Contenedor | Imagen | Para qué sirve |
| --- | --- | --- | --- |
| `db` | `sge_postgres` | `postgres:16-alpine` | Base de datos de Odoo |
| `odoo` | `sge_odoo` | `odoo:18.0` | Servidor de Odoo |
| `pgadmin` | `sge_pgadmin` | `dpage/pgadmin4:latest` | Gestor web de PostgreSQL |

### Red

Los tres servicios están en la red `sge-net`. Odoo encuentra la base de datos por su nombre de servicio (`db`).

### Volúmenes

| Volumen | Montaje en el contenedor | Qué guarda |
| --- | --- | --- |
| `sge_odoo_db_data` | `/var/lib/postgresql/data/pgdata` | Datos de PostgreSQL |
| `sge_odoo_web_data` | `/var/lib/odoo` | Filestore (adjuntos) y sesiones de Odoo |
| `sge_pgadmin_data` | `/var/lib/pgadmin` | Configuración de pgAdmin |

### Árbol de directorios

```text
SGE_DAM2/
|_ docs/
|   |_ img/                  capturas de pantalla de la documentación
|   |_ documentacion.md      este documento
|_ ud02-despliegue/
|   |_ config/
|       |_ odoo.conf         configuración del servidor Odoo
|_ ud05-modulo-custom/
|   |_ addons/               módulos propios de Odoo
|_ .env                      variables reales
|_ .env.example              plantilla de variables
|_ .gitignore                archivos que Git ignora
|_ docker-compose.yml        define servicios, red, volúmenes y puertos
|_ LICENSE
|_ README.md
```

## 4. Configuración previa y variables

### Variables de entorno (`.env`)

El `.env` se crea copiando `.env.example`. El `docker-compose.yml` tiene valores por defecto, pero son contraseñas simples, así que hay que cambiarlas.

| Variable | Para qué sirve | Ejemplo | Obligatoria |
| --- | --- | --- | --- |
| `POSTGRES_DB` | Base de datos inicial de PostgreSQL | `postgres` | No |
| `POSTGRES_USER` | Usuario de PostgreSQL que usa Odoo | `odoo` | No |
| `POSTGRES_PASSWORD` | Contraseña de ese usuario | `cambia_esta_clave_local` | Sí (cambiarla) |
| `POSTGRES_PORT` | Puerto de PostgreSQL en mi PC | `5432` | No |
| `ODOO_PORT` | Puerto de la web de Odoo en mi PC | `8069` | No |
| `ODOO_GEVENT_PORT` | Puerto del longpolling en mi PC | `8072` | No |
| `PGADMIN_EMAIL` | Usuario de pgAdmin | `alumno@sge.local` | No |
| `PGADMIN_PASSWORD` | Contraseña de pgAdmin | `cambia_esta_clave_pgadmin` | Sí (cambiarla) |
| `PGADMIN_PORT` | Puerto de pgAdmin en mi PC | `5050` | No |

### Directivas importantes de `odoo.conf`

| Directiva | Valor | Qué hace |
| --- | --- | --- |
| `addons_path` | `/usr/lib/python3/dist-packages/odoo/addons,/mnt/extra-addons` | Dónde busca módulos |
| `data_dir` | `/var/lib/odoo` | Carpeta de datos |
| `admin_passwd` | (está definida en el archivo) | Contraseña maestra para crear, borrar y restaurar bases de datos |
| `list_db` | `True` | Muestra el gestor de bases de datos en la web |
| `proxy_mode` | `False` | Desactivado porque no hay proxy inverso |
| `log_level` | `info` | Nivel de detalle de los logs |
| `limit_memory_soft` / `limit_memory_hard` | 2 GiB / 2,5 GiB | Memoria máxima por worker antes de reiniciarlo |
| `limit_time_cpu` / `limit_time_real` | 600 s / 1200 s | Tiempo máximo de CPU y real por petición |

## 5. Procedimiento de instalación

### 1. Clonar el repositorio

Primero clono el repositorio del profesor: <https://github.com/willeusa/SGE>

### 2. Crear el `.env`

Clono la plantilla, la paso a .env (sin .example) y cambio las contraseñas

### 3. Permisos

En Windows con Docker Desktop no he tenido que cambiar permisos.

### 4. Levantar el stack

Desde el terminal de VSCode:

```text
docker compose up -d
```

Resultado: se descargan las imágenes y se arrancan los contenedores.

![Despliegue del docker en VSCode](img/despliegue_docker.png)

### 5. Ver los contenedores

```text
docker compose ps
```

Resultado en el terminal: se ven los contenedores del paso anterior.

![Lista contenedores terminal](img/lista_contenedores_docker_terminal.png)

Lo mismo en Docker Desktop:

![Lista contenedores docker](img/lista_contenedores_docker.png)

Imágenes descargadas:

![Lista images docker](img/lista_images_docker.png)

### 6. Crear la base de datos

Entro a Odoo desde el navegador en `localhost:8069`. El puerto lo vi en la información de los contenedores del paso anterior, y viene del `docker-compose.yml` (`8069`).

![Odoo Primera conexion](img/odoo_create_database.png)

Relleno el formulario con:

- la contraseña maestra
- el nombre de la base de datos: `BD1`
- mi email corporativo y una contraseña
- idioma español y país España

### 7. Login

Inicio sesión con mi correo y contraseña.

![Odoo Login](img/odoo_login.png)

Esta es la pantalla de inicio.

![Odoo Inicio](img/odoo_inicio.png)

### 8. Módulos iniciales

Al crear la base de datos Odoo instala solo los módulos básicos. Las aplicaciones se instalan desde el menú Aplicaciones. Hago una instalación de prueba en el apartado 6.

## 6. Verificación y pruebas funcionales

### Estado de los contenedores

```text
docker compose ps
```

Tienen que aparecer `sge_postgres`, `sge_odoo` y `sge_pgadmin` en estado `Up [tiempo]`. El de PostgreSQL además tiene que poner `healthy`, porque es el único que tiene healthcheck.

![Lista contenedores terminal](img/lista_contenedores_docker_terminal.png)

### Logs

```text
docker compose logs odoo --tail 50
docker compose logs db --tail 50
```

En los logs de Odoo no debe haber líneas `ERROR` ni `CRITICAL`, y tiene que aparecer que el servicio HTTP está funcionando en el puerto 8069.

### URLs de acceso

| Servicio | URL |
| --- | --- |
| Odoo | <http://localhost:8069> |
| pgAdmin | <http://localhost:5050> |

### Pruebas de humo

| Prueba | Qué hago | Resultado esperado |
| --- | --- | --- |
| 1. Web de Odoo | Abrir `localhost:8069` | Sale el login (o el formulario de creación de BD si no hay ninguna) |
| 2. Login | Entrar en `BD1` con mi usuario | Se abre el menú de aplicaciones |
| 3. Instalar un módulo | Aplicaciones, instalar Contactos | El módulo aparece como instalado y el menú nuevo funciona |
| 4. Crear un dato | Crear un contacto de prueba | El contacto aparece en la lista |
| 5. Persistencia | `docker compose restart odoo` y volver a entrar | El contacto sigue ahí |

![Módulo instalado y contacto de prueba](img/prueba_contacto.png)

### Criterio de éxito

Doy el despliegue por bueno si los tres contenedores están en `Up` (PostgreSQL en `healthy`), no hay errores en los logs de Odoo, puedo iniciar sesión y crear datos, y los datos siguen después de reiniciar Odoo.

## 7. Seguridad y control de acceso

### Secretos fuera del repositorio

- Las contraseñas están en el `.env`, que está en el `.gitignore` (No se suben al repositorio en GitHub).
- Lo que se sube a Git es `.env.example`, que solo tiene valores de ejemplo.
- `odoo.conf` no tiene la contraseña de PostgreSQL.

### Contraseña maestra (`admin_passwd`)

Está escrita en `odoo.conf`, y ese archivo se sube a Git. En un entorno real habría que usar una contraseña larga y no subirla al repositorio.

### Gestor de bases de datos (`list_db`)

Está en `True`, así que cualquiera que llegue a `localhost:8069/web/database/manager` ve las bases de datos y puede intentar crear o borrar. Está protegido solo por la contraseña maestra.

### Puertos expuestos

| Puerto | Necesario desde fuera del contenedor |
| --- | --- |
| 8069 | Sí |
| 8072 | con la configuración por defecto Odoo no lo usa |
| 5432 | No |
| 5050 | Solo mientras uso pgAdmin |

### Proxy inverso y HTTPS

No lo uso, ahora mismo todo va por `localhost`.

## 8. Operación, respaldo y actualización

### Arrancar, parar y reiniciar

| Acción | Comando |
| --- | --- |
| Arrancar todo | `docker compose up -d` |
| Parar sin borrar nada | `docker compose stop` |
| Volver a arrancar | `docker compose start` |
| Reiniciar solo Odoo | `docker compose restart odoo` |
| Apagar y quitar contenedores (los datos se mantienen) | `docker compose down` |
| Apagar y borrar también los volúmenes (se pierden los datos, borra la base de datos) | `docker compose down -v` |

### Copia de seguridad

Entro en `localhost:8069/web/database/manager`, pulso Backup en la base de datos `BD1`, pongo la contraseña maestra y elijo el formato zip.

![Copia Seguridad Manager](img/copia_seguridad_manager.png)
![Copia Seguridad BD1](img/copia_seguridad_bd1.png)

### Restauración

En el mismo gestor pulso Restore Database, subo el zip, pongo la contraseña maestra y un nombre nuevo (por ejemplo `BD1_restaurada`). Compruebo que se abre y que los datos están.

### Actualización

Primero hago una copia de seguridad. Después:

```text
docker compose pull
docker compose up -d
```

## 9. Incidencias y resolución de problemas

### Puerto ocupado

- **Síntoma**: al hacer `docker compose up -d` sale un error parecido a `port is already allocated` o `Bind for 0.0.0.0:8069 failed`.
- **Causa**: otro programa (o otro contenedor) ya está usando ese puerto en mi PC.
- **Solución**: miro quién lo usa con `netstat -ano | findstr :8069`, y o lo cierro o cambio el puerto en el `.env` (por ejemplo `ODOO_PORT=8070`) y vuelvo a ejecutar `docker compose up -d`.
- **Verificación**: `docker compose ps` muestra el contenedor `running` y la web abre en el puerto nuevo.

### Odoo no se conecta a PostgreSQL tras cambiar la contraseña

- **Síntoma**: Odoo da error de conexión, y en los logs aparece `password authentication failed for user "odoo"`.
- **Causa**: cambié `POSTGRES_PASSWORD` en el `.env` después de haber creado el volumen. PostgreSQL solo usa esa variable la primera vez que crea la base de datos, así que el contenedor `db` sigue con la contraseña antigua y Odoo intenta entrar con la nueva.
- **Solución**: poner en el `.env` la contraseña antigua, o cambiarla dentro de PostgreSQL con `ALTER USER`. Si no importan los datos, `docker compose down -v` y volver a levantar.
- **Verificación**: `docker compose logs odoo` sin errores de conexión y login correcto en Odoo.

### Contraseña maestra incorrecta

- **Síntoma**: al crear, borrar o restaurar una base de datos, Odoo dice que la contraseña maestra no es correcta.
- **Causa**: no coincide con el `admin_passwd` de `odoo.conf`, o se cambió el archivo y no se reinició Odoo.
- **Solución**: revisar el valor en `odoo.conf` y ejecutar `docker compose restart odoo`.
- **Verificación**: el gestor de bases de datos deja crear una base de prueba.

### Internal Server Error en localhost:8069

- **Síntoma**: la web de Odoo muestra `Internal Server Error`.
- **Causa**: puse `POSTGRES_DB=BD1` en el `.env`. PostgreSQL creó una base de datos `BD1` vacía, sin las tablas de Odoo, y Odoo intentó usarla en vez de enseñarme el formulario de creación.
- **Solución**: dejar `POSTGRES_DB=postgres`, ejecutar `docker compose down -v` y `docker compose up -d`, y crear `BD1` desde el formulario de Odoo.
- **Verificación**: en `localhost:8069` aparece el formulario de creación de base de datos y se puede iniciar sesión.
