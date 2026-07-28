PHPost está construido con una arquitectura moderna que incluye un contenedor
de inyección de dependencias, sistema de hooks, routing avanzado y una capa
de base de datos robusta. Esta guía explica los componentes principales.

---

## 🏗️ Arquitectura general

PHPost sigue un patrón **MVC simplificado** con:

- **Modelo**: Clases en `src/Class/` que interactúan con la BD
- **Vista**: Plantillas Smarty en `themes/{theme}/templates/`
- **Controlador**: Archivos en `src/Php/` que coordinan la lógica

```
┌─────────────────────────────────────────────────────────┐
│                      NAVEGADOR                          │
└─────────────────────────┬───────────────────────────────┘
                          │ HTTP Request
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    .htaccess                             │
│              (Reescritura de URLs)                       │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   index.php                             │
│              (Front Controller)                          │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  header.php                             │
│         (Inicialización global)                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 1. Carga configuración                          │   │
│  │ 2. Inicia sesión                                │   │
│  │ 3. Resuelve dependencias (DI Container)         │   │
│  │ 4. Verifica seguridad (CSRF, bans)              │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│              src/Php/{seccion}.php                      │
│            (Controlador de página)                       │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Controller::page('seccion')->nivelAcceso()      │   │
│  │ Lógica de negocio con clases ts*                 │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  footer.php                             │
│         (Renderizado Smarty)                             │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│               RESPUESTA HTML                            │
└─────────────────────────────────────────────────────────┘
```

---

## 🔧 Contenedor de Inyección de Dependencias (DI)

PHPost usa un contenedor DI personalizado que resuelve dependencias
automáticamente mediante reflexión.

### Uso básico

```php
// Obtener una instancia (resuelve dependencias automáticamente)
$tsUser = Container::get(tsUser::class);

// Obtener con argumentos posicionales
$paginator = Container::get(Paginator::class, [$url, $totalItems]);

// Usar singleton (misma instancia siempre)
$tsCore = Container::get(tsCore::class);
$tsCore2 = Container::get(tsCore::class);
// $tsCore === $tsCore2 → true
```

### Registro manual

```php
// Registrar un factory
Container::factory(MiClase::class, function() {
    return new MiClase('valor personalizado');
});

// Registrar una instancia específica
Container::instance(MiClase::class, $miInstancia);
```

### Autowiring

El contenedor resuelve automáticamente las dependencias del constructor:

```php
class tsPosts {
    public function __construct(
        private tsCore $tsCore,      // Se resuelve automáticamente
        private tsUser $tsUser       // Se resuelve automáticamente
    ) {}
}

// Funciona sin registrar dependencias manualmente
$posts = Container::get(tsPosts::class);
```

---

## 🎛️ Controller - Control de acceso

El sistema `Controller` gestiona los niveles de acceso de las páginas.

### Niveles de acceso

| Nivel | Método | Constante | Descripción |
|-------|--------|-----------|-------------|
| 0 | `->everybody()` | `everybody` | Todos (público) |
| 1 | `->guest()` | `guest` | Solo invitados (no logueados) |
| 2 | `->members()` | `members` | Miembros registrados |
| 3 | `->moderator()` | `moderator` | Moderadores |
| 4 | `->admin()` | `admin` | Administradores |

### Uso en controladores

```php
<?php
require('header.php');

// Página pública
Controller::page('home')->everybody();

// Solo miembros registrados
Controller::page('agregar')->members();

// Solo administradores
Controller::page('admin')->admin();

// Control de nivel manual
$tsUser->setLevel(2); // Requiere nivel 2 o superior

// Exportar variables globales (legacy)
$ctx->exportLegacy();

require('footer.php');
```

### Jerarquía de niveles

```
admin (4) > moderator (3) > members (2) > guest (1) > everybody (0)
```

Un usuario con nivel superior tiene acceso a todos los niveles inferiores.

---

## 🗄️ Capa de Base de Datos

### Conexión PDO Singleton

```php
// Obtener instancia de conexión
$db = Database::getInstance();

// La conexión se reutiliza en toda la aplicación
```

### Fachada estática `DB`

```php
// Consultas simples
$usuario = DB::fetch("SELECT * FROM u_miembros WHERE user_id = :id", ['id' => 1]);

$usuarios = DB::fetchAll("SELECT * FROM u_miembros WHERE user_level >= :level", ['level' => 2]);

$existe = DB::exists("SELECT 1 FROM u_miembros WHERE user_email = :email", ['email' => $email]);

$nombre = DB::value("SELECT user_name FROM u_miembros WHERE user_id = :id", ['id' => 1]);

// CRUD
DB::insert('u_miembros', [
    'user_name' => 'Juan',
    'user_email' => 'juan@email.com',
    'user_level' => 2
]);

DB::update('u_miembros', [
    'user_level' => 3
], ['user_id' => 1]);

DB::delete('u_miembros', ['user_id' => 1]);

// Contadores
DB::increment('u_miembros', 'user_posts', ['user_id' => 1]);
DB::decrement('u_miembros', 'user_posts', ['user_id' => 1]);

// Upsert (insertar o actualizar)
DB::upsert('tabla', $data, ['campo_unico' => $valor]);
```

### Seguridad contra SQL Injection

Siempre usa parámetros preparados:

```php
// ✅ Correcto - Parámetros preparados
DB::fetch("SELECT * FROM u_miembros WHERE user_name = :name", ['name' => $userName]);

// ❌ Peligroso - Nunca hacer esto
DB::fetch("SELECT * FROM u_miembros WHERE user_name = '$userName'");
```

---

## 🪝 Sistema de Hooks

Los hooks permiten ejecutar código en puntos específicos sin modificar
el código fuente.

### Registrar un hook

```php
Hook::register('header', fn() => Ads::show('header'));
Hook::register('footer', fn() => Analytics::show(), 10); // Prioridad 10
```

### Renderizar hooks

```php
// Ejecutar todos los hooks registrados y retornar HTML
$html = Hook::render('header');
```

### Uso en plantillas Smarty

```smarty
{* En main_header.tpl *}
{$hook->header}

{* En main_footer.tpl *}
{$hook->footer}
```

### Ejemplo práctico: Publicidad

```php
// En un archivo de inicialización
Hook::register('header', function() {
    return '<div class="banner-top">Anuncio aquí</div>';
});

Hook::register('sidebar', function() {
    return '<div class="sidebar-ads">Anuncios laterales</div>';
}, 5); // Prioridad 5
```

---

## 🛣️ Sistema de Routing

### Definición de rutas

PHPost usa Apache `.htaccess` para reescritura de URLs:

```apache
# URL amigable → Archivo PHP
RewriteRule ^fotos$ src/Php/fotos.php [L]
RewriteRule ^posts/([0-9]+)/([a-z0-9-]+)$ src/Php/posts.php?id=$1&slug=$2 [L]
```

### Generación de URLs

```php
// En PHP
$url = $tsRoutes->url;           // URL raíz del sitio
$canonical = $tsRoutes->canonical; // URL canónica actual

// Rutas de assets
$cssUrl = $tsRoutes->assets->css;    // /assets/css
$jsUrl = $tsRoutes->assets->js;      // /assets/js

// Rutas del theme activo
$themeCss = $tsRoutes->tema->css;    // /themes/{theme}/css
$themeJs = $tsRoutes->tema->js;      // /themes/{theme}/js
```

### En plantillas Smarty

```smarty
<link rel="stylesheet" href="{$tsRoutes.tema.css}/mi-estilo.css">
<script src="{$tsRoutes.tema.js}/mi-script.js"></script>
<a href="{$tsRoutes.url}/perfil/{$tsUser->uid}">Mi perfil</a>
```

---

## 📡 API RESTful

### Estructura de endpoints

Cada archivo en `src/Api/` define un array `ACTIONS`:

```php
const ACTIONS = [
    'posts-ver' => [
        'nivel' => 0,        // Acceso público
        'template' => false, // Retorna JSON
        'ajax' => true       // Solo peticiones AJAX
    ],
    'posts-crear' => [
        'nivel' => 2,        // Solo miembros
        'template' => false,
        'ajax' => true
    ],
    'posts-borrar' => [
        'nivel' => 4,        // Solo admin
        'template' => false,
        'ajax' => true
    ],
];
```

### Convención de nombres de acciones

```
{seccion}-{accion}[-{sub-accion}]
```

Ejemplos:
- `posts-ver` → Ver posts
- `posts-crear` → Crear post
- `posts-admin-borrar` → Borrar post (acción admin)
- `usuario-seguir` → Seguir usuario

### Uso desde JavaScript

```javascript
// Petición AJAX a la API
$.ajax({
    url: '/posts-crear',
    type: 'POST',
    data: {
        titulo: 'Mi post',
        contenido: 'Contenido del post',
        categoria: 1
    },
    success: function(response) {
        if (response.success) {
            console.log('Post creado:', response.data);
        }
    }
});
```

---

## 📝 Sistema de Logging

PHPost incluye un sistema de logging PSR-like.

### Uso

```php
use PHPost\Logger\Logger;
use PHPost\Logger\LogLevel;

// Registrar un mensaje
Logger::log(LogLevel::INFO, 'Usuario registrado', ['user_id' => 123]);

// Registrar un error
Logger::error('Error en la base de datos', ['query' => $query]);

// Registrar en un canal específico
Logger::channel('payments')->info('Pago procesado', ['amount' => 50]);
```

### Niveles de log

| Nivel | Constante | Uso |
|-------|-----------|-----|
| DEBUG | `LogLevel::DEBUG` | Información de depuración |
| INFO | `LogLevel::INFO` | Información general |
| WARNING | `LogLevel::WARNING` | Advertencias |
| ERROR | `LogLevel::ERROR` | Errores |
| CRITICAL | `LogLevel::CRITICAL` | Errores críticos |

---

## 🔒 Seguridad

### Protección CSRF

```php
// Generar token
$token = CsrfToken::generate();

// En plantillas Smarty
<input type="hidden" name="csrf_token" value="{$tsToken}">

// Validar automáticamente en POST/PUT/PATCH/DELETE
// El sistema valida el token automáticamente
```

### Headers de seguridad

El `.htaccess` incluye headers automáticos:

```apache
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "geolocation=(), midi=(), ..."
```

### Hashing de contraseñas

PHPost usa Argon2id (el algoritmo más seguro actualmente):

```php
// Crear hash
$hash = password_hash($password, PASSWORD_ARGON2ID);

// Verificar
if (password_verify($input, $hash)) {
    // Contraseña correcta
}
```

---

## 🧩 Plugins Smarty

PHPost incluye plugins personalizados para Smarty:

### `{meta}`

Genera meta tags automáticamente:

```smarty
{meta description="Descripción" og=true twitter=true}
```

### `{load}`

Carga archivos CSS/JS con dependencias:

```smarty
{load file=['estilo','phpost'] type="css"}
{load file='main' type="js" cache=true}
```

### `{csrf}`

Inyecta tokens CSRF:

```smarty
{csrf}
<input type="hidden" name="token" value="{$token}">
```

---

## 📊 Resumen de tecnologías

| Componente | Tecnología | Versión |
|------------|------------|---------|
| Backend | PHP | 8.5+ |
| Templates | Smarty | 5.8.2 |
| Frontend JS | jQuery | 4.0.0 |
| Database | MariaDB | 10.6+ |
| Password Hashing | Argon2id | Nativo PHP |
| DI Container | Custom | - |
| Router | Apache mod_rewrite | - |

---

## ✅ Mejores prácticas de arquitectura

1. **Usa el DI Container**: Resuelve dependencias en lugar de crear instancias manualmente
2. **Siguen los niveles de acceso**: Usa `Controller::page()` para control de acceso
3. **Parámetros preparados**: Nunca concatenes SQL directamente
4. **Hooks en lugar de modificar core**: Usa hooks para extender funcionalidad
5. **API para AJAX**: Usa endpoints de API para peticiones asíncronas
6. **Templates Smarty**: Mantén la lógica fuera de las plantillas
