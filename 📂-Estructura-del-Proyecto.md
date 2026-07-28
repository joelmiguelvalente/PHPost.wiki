Esta guía describe la estructura completa del proyecto PHPost y el propósito
de cada directorio y archivo principal.

---

## 📂 Estructura general

```
PHPost/
├── assets/              ← Recursos frontend (JS, CSS, imágenes)
├── config/              ← Configuración del sistema
├── install/             ← Asistente de instalación
├── migration/           ← Sistema de migraciones
├── src/                 ← Lógica de negocio (PHP)
├── storage/             ← Archivos generados (runtime)
├── themes/              ← Sistema de themes
├── views/               ← Vistas y paneles
├── index.php            ← Punto de entrada principal
├── header.php           ← Inicialización global
├── footer.php           ← Renderizado de plantillas
├── phpost               ← CLI herramienta
├── version              ← Versión actual (3.9.10)
├── .htaccess            ← Reglas de reescritura Apache
├── README.md            ← Documentación principal
└── LICENSE              ← Licencia MIT
```

---

## 📁 `src/` - Lógica de negocio

El corazón de PHPost. Contiene toda la lógica de la aplicación.

```
src/
├── Api/                 ← Endpoints de API (27 archivos)
├── Class/               ← Clases de negocio (35 archivos)
├── Database/            ← Capa de base de datos (PDO)
├── Extras/              ← Helpers auxiliares
├── Helpers/             ← Helpers de presentación
├── Libs/                ← Extensiones Smarty
├── Logger/              ← Sistema de logging
├── Php/                 ← Controladores de página (20 archivos)
├── Senders/             ← Sistema de email (PHPMailer)
└── Utils/               ← Utilidades del sistema
```

### `src/Api/` - Endpoints de API

Manejan peticiones AJAX/JSON. Cada archivo define un array `ACTIONS` con
las acciones disponibles y sus configuraciones.

| Archivo | Propósito |
|---------|-----------|
| `api.posts.php` | CRUD de posts |
| `api.tema.php` | Gestión de themes |
| `api.usuario.php` | Gestión de usuarios |
| `api.mensajes.php` | Sistema de mensajes |
| `index.php` | Router de API |

### `src/Class/` - Clases de negocio

Clases PHP con lógica de negocio. Prefijo `c.*.php` para archivos,
clases con prefijo `ts*`.

| Archivo | Clase | Propósito |
|---------|-------|-----------|
| `c.posts.php` | `tsPosts` | Lógica de posts |
| `c.miembros.php` | `tsMiembros` | Gestión de usuarios |
| `c.themes.php` | `tsThemes` | Sistema de themes |
| `c.mensajes.php` | `tsMensajes` | Mensajería privada |

### `src/Database/` - Capa de base de datos

Wrapper PDO con patrón Singleton y fachada estática.

| Archivo | Propósito |
|---------|-----------|
| `Database.php` | Conexión PDO Singleton |
| `DB.php` | Fachada estática con helpers |

**Funciones principales de `DB`:**
```php
DB::fetch($sql, $params);      // Obtener una fila
DB::fetchAll($sql, $params);   // Obtener todas las filas
DB::insert('tabla', $data);    // Insertar registro
DB::update('tabla', $data, $where); // Actualizar registro
DB::delete('tabla', $where);   // Eliminar registro
DB::value($sql, $params);      // Obtener un valor
DB::exists($sql, $params);     // Verificar existencia
```

### `src/Extras/` - Helpers auxiliares

| Archivo | Propósito |
|---------|-----------|
| `bbcode.php` | Parser de BBCode |
| `functions.php` | Funciones helper globales |
| `upload.php` | Sistema de subida de archivos |
| `image.php` | Manipulación de imágenes |

### `src/Helpers/` - Helpers de presentación

| Archivo | Propósito |
|---------|-----------|
| `Admin.php` | Helpers de administración |
| `Avatar.php` | Generación de avatares |
| `Core.php` | Helpers generales |
| `Post.php` | Helpers de posts |
| `Url.php` | Helpers de URLs |
| `User.php` | Helpers de usuarios |

### `src/Php/` - Controladores de página

Cada archivo es el punto de entrada para una sección del sitio.

| Archivo | Sección | URL |
|---------|---------|-----|
| `home.php` | Inicio | `/` |
| `posts.php` | Posts | `/posts` |
| `perfil.php` | Perfil | `/perfil/{user}` |
| `agregar.php` | Crear post | `/agregar` |
| `fotos.php` | Galería | `/fotos` |
| `cuenta.php` | Configuración | `/cuenta` |
| `buscador.php` | Búsqueda | `/buscador` |
| `admin.php` | Administración | `/admin` |
| `mensajes.php` | Mensajes | `/mensajes` |
| `login.php` | Login | `/login` |

### `src/Utils/` - Utilidades del sistema

```
Utils/
├── Http/                ← HTTP (Routes, Request, Response)
├── Media/               ← Media (ThemeManifest, Upload)
├── Misc/                ← Misceláneos (Controller, Generator, Hook)
├── Security/            ← Seguridad (CSRF, Tokens)
└── Theme/               ← Themes (Container, Themes)
```

| Archivo | Propósito |
|---------|-----------|
| `Container.php` | Contenedor de inyección de dependencias |
| `Controller.php` | Control de acceso a páginas |
| `Generator.php` | Generador de secciones |
| `Hook.php` | Sistema de hooks/eventos |
| `Routes.php` | Gestión de URLs |
| `Themes.php` | Gestión de themes |

---

## 📁 `config/` - Configuración

```
config/
├── AbstractConfig.php        ← Clase base de configuración
├── Config.php                ← Fachada de configuración
├── Config.Application.php    ← Configuración de la aplicación
├── Config.Database.php       ← Configuración de BD
├── Config.Mailer.php         ← Configuración de email
├── Config.Errors.php         ← Configuración de errores
├── bootstrap.php             ← Autoload y constantes
└── bootstrap.session.php     ← Configuración de sesiones
```

### Uso de configuración

```php
// Acceder con notación de puntos
Config::app('site.name');           // Nombre del sitio
Config::app('security.password.algorithm'); // Algoritmo de hash
Config::db('hostname');             // Host de BD
Config::mail('host');               // Host SMTP
```

### Archivos de configuración local

Para desarrollo, crea archivos `.local.php` que sobreescriban valores:

```
config/
├── Config.Application.php
├── Config.Application.local.php  ← Solo en desarrollo
```

El archivo `dev.local` en la raíz activa esta funcionalidad.

---

## 📁 `themes/` - Sistema de themes

```
themes/
├── default/              ← Theme principal
├── default_v2/           ← Theme alternativo
└── {mi-theme}/           ← Tus themes personalizados
```

Cada theme contiene:
- `info.theme` - Manifiesto (obligatorio)
- `css/` - Hojas de estilo por sección
- `js/` - Scripts por sección
- `images/` - Imágenes del theme
- `templates/` - Plantillas Smarty

Ver [Cómo crear un Theme](🎨-Cómo-crear-un-Theme-para-PHPost.md) para más detalles.

---

## 📁 `storage/` - Archivos generados

```
storage/
├── avatar/        ← Fotos de perfil de usuarios
├── backups/       ← Copias de seguridad
├── cache/         ← Caché del sistema
├── logs/          ← Logs de errores
├── media/         ← Multimedia subida
└── uploads/       ← Archivos adjuntos
```

> ⚠️ Esta carpeta debe tener permisos de escritura (`0777`).

---

## 📁 `views/` - Vistas

```
views/
├── generator.panel.php    ← Panel web del generador
├── error.pages.php        ← Páginas de error
├── components/            ← Componentes reutilizables
└── dashboard/             ← Vistas del panel admin
```

---

## 📁 `install/` - Asistente de instalación

```
install/
├── index.php              ← Punto de entrada
├── src/
│   ├── step.php           ← Clase Step (flujo del wizard)
│   ├── Connection.php     ← Conexión a BD
│   ├── collections.php    ← Definición de tablas
│   └── helpers.php        ← Funciones helper
├── pasos/                 ← 7 pasos del instalador
│   ├── bienvenida.php
│   ├── permisos.php
│   ├── base_de_datos.php
│   ├── datos_phpmailer.php
│   ├── datos_sitio.php
│   ├── datos_admin.php
│   └── finalizar.php
└── sql/
    └── events.sql         ← Eventos programados de MariaDB
```

---

## 📁 `migration/` - Sistema de migraciones

```
migration/
├── index.php              ← Panel web de migraciones
├── app.php                ← Bootstrap y conexión
├── migrar.php             ← Ejecutor de migraciones
├── .htaccess              ← Seguridad
└── data/                  ← Archivos de migración
    ├── sessions.php
    └── varbinary.php
```

Ver [Cómo crear una migración](🗄️-Cómo-crear-una-migración.md) para más detalles.

---

## 📄 Archivos principales de la raíz

| Archivo | Propósito |
|---------|-----------|
| `index.php` | Punto de entrada principal (front controller) |
| `header.php` | Inicialización global (sesión, DI, seguridad) |
| `footer.php` | Renderizado de plantillas Smarty |
| `phpost` | CLI para generar secciones |
| `version` | Contiene la versión actual (`3.9.10`) |
| `.htaccess` | Reglas de reescritura y seguridad |
| `composer.json` | Dependencias PHP |

---

## 🔗 Flujo de una petición típica

```
1. Usuario accede a /fotos
         ↓
2. .htaccess reescribe a index.php?do=fotos
         ↓
3. index.php carga header.php
         ↓
4. header.php:
   - Carga config/bootstrap.php
   - Inicia sesión
   - Resuelve dependencias (DI Container)
   - Verifica bans y seguridad
         ↓
5. src/Php/fotos.php se ejecuta
   - Controller::page('fotos')->everybody()
   - Lógica de la sección
         ↓
6. footer.php renderiza template Smarty
   - themes/{theme}/templates/t.fotos.tpl
         ↓
7. Respuesta HTML al navegador
```
