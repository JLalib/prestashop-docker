# 🛒 PrestaShop - Plataforma E-commerce Open Source

[![GitHub last commit](https://img.shields.io/github/last-commit/genbyte/prestashop-docker?style=for-the-badge)](https://github.com/genbyte/prestashop-docker)
[![Docker Pulls](https://img.shields.io/docker/pulls/prestashop/prestashop?style=for-the-badge)](https://hub.docker.com/_/prestashop)
[![License](https://img.shields.io/github/license/genbyte/prestashop-docker?style=for-the-badge)](LICENSE)

## 📋 Descripción general
PrestaShop es una aplicación web de comercio electrónico de código abierto, escrita en PHP, altamente personalizable, con soporte para múltiples idiomas, pasarelas de pago y diseño responsive tanto en frontend como en backoffice. La versión 9.0, lanzada en junio de 2025, requiere PHP 8.1+ y MySQL 5.6+ (o compatibles como MariaDB y Percona Server). Este repositorio proporciona un entorno de desarrollo basado en Docker listo para usar con un solo comando, incluyendo base de datos MySQL, servidor web Apache/PHP y herramienta de testing de emails Maildev.

## ✨ Características principales
- Arquitectura extensible con sistema de módulos y temas que permite sobrescribir componentes y comportamientos por defecto.
- Multiidioma y multimoneda con traducción disponible en numerosos idiomas y localización para múltiples países.
- Diseño responsive adaptable tanto en la tienda pública como en el panel de administración.
- Integración de pagos con soporte para los principales servicios de pago del mercado.
- Entorno Docker integrado con `docker-compose.yml` que incluye servicios para MySQL, PrestaShop y Maildev para testing de emails.
- Modo desarrollo con variables de entorno para activar modo debug, SSL, reinstalación automática y credenciales personalizables.

## 📋 Requisitos del sistema
- PHP 8.1 o superior
- MySQL 5.6+ (MySQL, MariaDB, Percona Server)
- Servidor web Apache o Nginx (recomendado)
- Herramienta de administración de base de datos como phpMyAdmin
- Docker y Docker Compose para entorno de desarrollo containerizado

## 🐳 Instalación

### Clonar el repositorio
```bash
git clone https://github.com/PrestaShop/PrestaShop.git
cd PrestaShop
```

### Iniciar entorno Docker
Utiliza el Makefile incluido para levantar los contenedores de desarrollo (MySQL, PrestaShop, Maildev):
```bash
make docker-start
```

O bien, personaliza las variables de entorno y levanta los contenedores con Docker Compose:
```bash
export ADMIN_MAIL=tu-email@ejemplo.com
export ADMIN_PASSWD=TuPasswordSeguro
export HTTP_HOST_PORT=8001

docker compose up -d
```

### docker-compose.yml de ejemplo
```yaml
version: '3.8'

services:
  prestashop-git:
    image: prestashop/prestashop:9.0
    container_name: prestashop
    ports:
      - "${HTTP_HOST_PORT:-8001}:80"
    environment:
      - ADMIN_MAIL=${ADMIN_MAIL:-demo@prestashop.com}
      - ADMIN_PASSWD=${ADMIN_PASSWD:-Pr3st4Sh0P}
      - PS_COUNTRY=${PS_COUNTRY:-es}
      - PS_LANGUAGE=${PS_LANGUAGE:-es}
      - PS_PREFIX=${PS_PREFIX:-ps_}
      - PS_DEV_MODE=${PS_DEV_MODE:-0}
      - PS_ENABLE_SSL=${PS_ENABLE_SSL:-0}
      - PS_ERASE_DB=${PS_ERASE_DB:-0}
      - DB_HOST=db
      - DB_PORT=3306
      - DB_USER=root
      - DB_PASS=prestashop
      - DB_NAME=prestashop
    volumes:
      - prestashop_data:/var/www/html
    depends_on:
      - db
    networks:
      - prestashop-net

  db:
    image: mysql:8.4
    container_name: prestashop-db
    ports:
      - "${DB_HOST_PORT:-3306}:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=prestashop
      - MYSQL_DATABASE=prestashop
    volumes:
      - prestashop-db:/var/lib/mysql
    networks:
      - prestashop-net

  maildev:
    image: maildev/maildev:2
    container_name: prestashop-maildev
    ports:
      - "${MAILDEV_UI_HOST_PORT:-1080}:1080"
      - "1025:1025"
    networks:
      - prestashop-net

volumes:
  prestashop_data:
  prestashop-db:

networks:
  prestashop-net:
    name: ${NETWORK_NAME:-prestashop-net}
```

## ⚙️ Configuración
1. **Personalización de puertos y red**: Modifica `docker-compose.yml` o usa variables de entorno para cambiar puertos HTTP/HTTPS, MySQL, Maildev y nombre de red Docker.
   ```bash
   export HTTP_HOST_PORT=8080
   export HTTPS_HOST_PORT=8443
   export DB_HOST_PORT=3307
   export MAILDEV_UI_HOST_PORT=1081
   export NETWORK_NAME=mi-red-prestashop
   docker compose up -d
   ```
2. **Configuración de instalación automática**: Controla el comportamiento del instalador automático mediante variables de entorno: país, idioma, prefijo de tablas, modo debug, SSL, borrado de base de datos previa.
   ```bash
   export PS_COUNTRY=es
   export PS_LANGUAGE=es
   export PS_PREFIX=mi_
   export PS_DEV_MODE=1
   export PS_ENABLE_SSL=1
   export PS_ERASE_DB=1
   docker compose up -d
   ```
3. **Habilitar Xdebug para depuración**: Activa la extensión Xdebug en el contenedor PHP pasando el argumento `INSTALL_XDEBUG` al build.
   ```bash
   export INSTALL_XDEBUG=true
   docker compose build --no-cache prestashop-git
   docker compose up -d
   ```
4. **Configuración de Blackfire Profiler**: Integra Blackfire para profiling de rendimiento activando las variables correspondientes.
   ```bash
   export BLACKFIRE_ENABLE=1
   export BLACKFIRE_SERVER_ID=tu-server-id
   export BLACKFIRE_SERVER_TOKEN=tu-server-token
   docker compose up -d
   ```

## 🚀 Primeros pasos
1. Clona el repositorio oficial de PrestaShop desde GitHub para obtener el código fuente de desarrollo.
2. Inicia el entorno Docker con `make docker-start` o `docker compose up -d`.
3. Accede a la tienda pública en `http://localhost:8001` (puerto configurable vía `HTTP_HOST_PORT`).
4. Accede al backoffice en `http://localhost:8001/admin-dev` con credenciales por defecto: `demo@prestashop.com` / `Pr3st4Sh0P` (personalizables vía `ADMIN_MAIL` y `ADMIN_PASSWD`).
5. Inspecciona emails en Maildev en `http://localhost:1080` (SMTP en puerto 1025).
6. Conéctate a la base de datos MySQL en el puerto `3306` del host (usuario `root`, contraseña `prestashop`, base de datos `prestashop`).

## 💡 Casos de uso
- Desarrollo y testing de módulos y temas personalizados para PrestaShop.
- Creación de tiendas online de cualquier tamaño con gestión completa de catálogo, pedidos, clientes y pagos.
- Entornos de staging y preproducción replicando la configuración de producción.
- Contribución al core de PrestaShop mediante pull requests y reporte de issues.
- Aprendizaje de arquitectura e-commerce en PHP con Symfony y Doctrine.

## 🔒 Acceso remoto seguro (opcional)
Para acceder de forma segura a tu instancia de PrestaShop desde fuera de tu red local, se recomienda utilizar un túnel seguro como Cloudflare Tunnel, WireGuard o un reverse proxy con SSL (por ejemplo, Nginx Proxy Manager o Traefik). Nunca expongas los puertos de MySQL o phpMyAdmin directamente a Internet sin autenticación y cifrado adecuados.

## 🛠️ Gestión y mantenimiento
- **Detener y eliminar contenedores**: Para los servicios y elimina contenedores, redes y volúmenes creados.
  ```bash
  docker compose down -v
  ```
- **Reinstalación limpia**: Elimina el archivo de configuración generado para forzar una nueva instalación automática al reiniciar.
  ```bash
  rm -f app/config/parameters.php
  docker compose restart prestashop-git
  ```
- **Actualizar código fuente**: Actualiza el repositorio local y reconstruye la imagen Docker si hay cambios en dependencias o Dockerfile.
  ```bash
  git pull origin develop
  docker compose build --no-cache prestashop-git
  docker compose up -d
  ```
- **Acceso a logs y shell**: Consulta logs del contenedor principal o abre una shell interactiva para tareas de mantenimiento.
  ```bash
  docker compose logs -f prestashop-git
  docker compose exec prestashop-git bash
  ```

## 📝 Licencia
Este proyecto está bajo la licencia Open Software License (OSL) v3.0. Consulta el archivo `LICENSE` para más información.

---
📖 **Artículo relacionado:** [PrestaShop: Plataforma E-commerce Open Source para Desarrollo y Producción](https://genbyte.blogspot.com/2026/12/prestashop-plataforma-e-commerce-open.html)