---
title: 'xPlaya: instala un CRM open source configurable con IA'
date: '24-12-2026 17:19'
author: porquero
ia: asistido
taxonomy:
    tool: [xplaya]
    resource: [tutorial]
    country: [chile]
metadata:
    description: 'Instala xPlaya, un CRM open source en Symfony para equipos que necesitan configurar entidades, permisos y reglas desde la interfaz o con IA.'
faq:
    -
        q: '¿Qué es xPlaya?'
        a: 'xPlaya es un motor CRM de código abierto con licencia MIT, construido sobre Symfony 7.4 LTS. Permite definir entidades, campos, permisos, reglas y flujos de aprobación desde la interfaz.'
    -
        q: '¿Qué requisitos tiene xPlaya para instalarse?'
        a: 'Necesita Git, PHP 8.2 o superior, Composer 2 y MariaDB 10.6 o superior, o MySQL 8. PHP debe tener las extensiones pdo_mysql, mbstring, xml, curl, zip, bcmath y dom.'
    -
        q: '¿xPlaya funciona sin una clave de IA?'
        a: 'Sí. La IA es opcional y se usa en la pantalla Setup IA para proponer planes de configuración. Sin clave, esa pantalla acepta planes pegados a mano y el resto del sistema funciona igual.'
    -
        q: '¿Puedo usar xPlaya en un proyecto comercial?'
        a: 'Sí. La licencia MIT permite usar, copiar, modificar y distribuir xPlaya en proyectos comerciales, siempre que conserves el aviso de copyright y la licencia.'
sources:
    -
        title: 'Repositorio de xPlaya en GitHub'
        url: 'https://github.com/porquero/xPlaya'
    -
        title: 'Guía de instalación de xPlaya (INSTALL.md)'
        url: 'https://github.com/porquero/xPlaya/blob/HEAD/INSTALL.md'
---

xPlaya es un CRM de código abierto que se adapta a cada negocio desde la interfaz: entidades, campos, permisos, reglas y flujos de aprobación se administran como datos. Sirve a equipos y desarrolladores que necesitan un sistema a medida y quieren partir de una base ya construida. También permite describir un requerimiento en lenguaje natural para que una IA proponga la configuración y una persona la revise antes de ejecutarla.

## Qué puedes configurar

Una entidad nueva ya incluye listado con búsqueda, detalle, formularios, borrado, exportación a CSV, permisos, menú e historial.

| Área | Qué ofrece |
|---|---|
| Modelo de datos | Entidades, campos y relaciones desde `/admin/schema`, con validaciones y campos calculados |
| Permisos | Combinación de rol, entidad, acción y alcance (propio, equipo o todo), con excepciones por campo |
| Reglas automáticas | Acciones al crear, modificar o borrar registros, y reglas programadas con cron |
| Aprobaciones | Tareas con botones como Aprobar o Rechazar, cuya respuesta activa otra regla |
| Interfaz | Diseño del detalle con arrastrar y soltar, columnas y menú configurables, modo claro y oscuro |

xPlaya toma ideas de ingeniería de EspoCRM, como la administración de entidades sin código y el motor de permisos. Su base técnica es Symfony 7.4 LTS, con consultas a través de Doctrine DBAL y sin ORM.

## Requisitos

- Git y acceso a internet.
- PHP 8.2 o superior, con las extensiones `pdo_mysql`, `mbstring`, `xml`, `curl`, `zip`, `bcmath` y `dom`.
- Composer 2.
- MariaDB 10.6 o superior, o MySQL 8.

## Cómo instalarlo en desarrollo

### 1. Clona el repositorio e instala las dependencias

```bash
git clone https://github.com/porquero/xPlaya.git
cd xPlaya/backend
composer install
```

Los pasos siguientes se ejecutan desde `backend/`.

### 2. Crea la base de datos

Cambia la clave del ejemplo por una propia:

```bash
mysql -u root -p -e "CREATE DATABASE xplaya CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p -e "CREATE USER 'xplaya'@'localhost' IDENTIFIED BY 'CAMBIA_ESTA_CLAVE';"
mysql -u root -p -e "GRANT ALL PRIVILEGES ON xplaya.* TO 'xplaya'@'localhost';"
```

Carga el esquema y los datos de ejemplo:

```bash
mysql -u xplaya -p xplaya -e "source ../database/schema.sql"
mysql -u xplaya -p xplaya -e "source ../database/seed_demo.sql"
```

El archivo `seed_demo.sql` trae roles, usuarios, el menú lateral y un CRM B2B de demostración. Si lo omites, el menú queda vacío.

### 3. Configura el entorno

Crea el archivo `backend/.env.local`, que Git ignora:

```ini
APP_ENV=dev
APP_DEBUG=1
APP_SECRET=una-cadena-aleatoria-larga
DATABASE_URL="mysql://xplaya:CAMBIA_ESTA_CLAVE@127.0.0.1:3306/xplaya?serverVersion=10.11.14-MariaDB&charset=utf8mb4"
```

Ajusta `serverVersion` a tu servidor, por ejemplo `8.0.36` para MySQL 8. Puedes generar `APP_SECRET` con este comando:

```bash
php -r "echo bin2hex(random_bytes(16));"
```

### 4. Registra las migraciones y descarga la interfaz

```bash
php bin/console xplaya:migrate --baseline
php bin/console importmap:install
```

El primer comando se ejecuta una sola vez. Marca como aplicadas las migraciones que `schema.sql` ya contiene, para que las próximas actualizaciones partan desde ahí. El segundo descarga los archivos de la interfaz.

### 5. Crea el usuario administrador

Los usuarios de ejemplo vienen sin contraseña. Elige uno, asígnale una clave y dale acceso de administración:

```bash
php bin/console xplaya:user:set-password camila.soto@example.com
php bin/console xplaya:user:set-admin camila.soto@example.com
```

### 6. Inicia el servidor

```bash
php -S 127.0.0.1:8000 -t public
```

Abre `http://127.0.0.1:8000/login` e ingresa con el correo y la contraseña del paso anterior. Este servidor es solo para desarrollo. Para publicar el sistema, sigue la sección de producción de la [guía de instalación](https://github.com/porquero/xPlaya/blob/HEAD/INSTALL.md).

## Cómo configurar el CRM con IA

La pantalla `/admin/setup-ia` convierte un requerimiento escrito en un plan de configuración. El README da este ejemplo:

> necesito llevar proveedores y órdenes de compra, y que un descuento sobre 10% requiera aprobación

El proceso tiene cuatro pasos:

1. Escribes el requerimiento.
2. La IA propone un plan de operaciones.
3. xPlaya valida el plan contra el esquema real.
4. Tú lo revisas y lo ejecutas.

Para activar la generación con Claude, agrega estas variables a `backend/.env.local`:

```ini
AI_PROVIDER=claude
ANTHROPIC_API_KEY=sk-ant-...
```

También puedes usar OpenRouter:

```ini
AI_PROVIDER=openrouter
OPENROUTER_API_KEY=sk-or-...
```

Las claves se guardan solo en el servidor.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| La pantalla se ve sin estilos | Ejecuta `php bin/console importmap:install` y comprueba que `.env.local` tenga `APP_DEBUG=1` |
| Un cambio en `.env.local` no se aplica | Ejecuta `php bin/console cache:clear` |
| El sistema rechaza a un usuario de ejemplo | Asígnale una contraseña con `xplaya:user:set-password` |
| `/admin` responde acceso denegado | Otorga el privilegio con `xplaya:user:set-admin` |
| El menú lateral aparece vacío | Carga `seed_demo.sql` |

## Cómo extenderlo

El motor vive en `packages/xplaya-core` y el código propio de cada cliente va en `backend/src/Custom/`. Cada cliente usa su propia instancia.

El repositorio incluye un archivo `CLAUDE.md` con las reglas del proyecto y una carpeta `.claude/` con skills para agentes de IA, como crear una entidad o agregar un campo. La herramienta Deptrac verifica los límites entre las capas del código.

## Estado y licencia

Según el README, ya funcionan la autenticación, los permisos, la API, la administración del esquema, las reglas, Setup IA y el historial. Entre lo pendiente están una API para el historial, un feed global de actividad y más permisos globales.

xPlaya se publica con licencia MIT. El diagrama de reglas usa bpmn-js, cuya licencia exige mantener visible su marca de agua.

## Mi experiencia

Desarrollador web con alma open source https://www.coderlat.com/aportes/porquero
