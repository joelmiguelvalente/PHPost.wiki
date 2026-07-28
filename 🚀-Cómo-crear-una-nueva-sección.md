PHPost incluye un sistema de generación automática de secciones que crea
todos los archivos necesarios para una nueva funcionalidad. Esta guía te
enseña a usar tanto la herramienta CLI como el panel visual.

---

## 🚀 Método 1: Usando la CLI `phpost`

La forma más rápida de crear una nueva sección es usando la línea de comandos.

### Sintaxis básica

```bash
php phpost make:section <nombre> [opciones]
```

### Opciones disponibles

| Opción | Descripción |
|--------|-------------|
| `--api` | Genera también el archivo de API (`src/Api/api.{nombre}.php`) |
| `--css` | Genera también la hoja de estilos (`themes/{theme}/css/{nombre}.css`) |
| `--js` | Genera también el script (`themes/{theme}/js/{nombre}.js`) |
| `--theme=nombre` | Especifica el theme destino (por defecto: `default`) |

### Ejemplos

```bash
# Crear sección básica (solo PHP, Class y Template)
php phpost make:section fotos

# Crear sección con API, CSS y JS
php phpost make:section videos --api --css --js

# Crear sección en un theme específico
php phpost make:section galeria --api --theme=dark-mode

# Crear sección con todas las opciones
php phpost make:section eventos --api --css --js --theme=default
```

### Validación del nombre

El nombre debe cumplir estas reglas:
- Debe empezar con una **letra minúscula**
- Solo puede contener **letras minúsculas, números y guiones bajos**
- Longitud: **2-31 caracteres**
- Expresión regular: `/^[a-z][a-z0-9_]{1,30}$/`

**Nombres válidos:** `fotos`, `videos_2`, `mi_seccion`
**Nombres inválidos:** `Fotos`, `mi-seccion`, `123test`, `a`

### Salida del comando

El comando muestra resultados con colores:
- 🟢 **Verde**: Archivos creados exitosamente
- ⚪ **Gris**: Archivos omitidos (ya existían)
- 🔴 **Rojo**: Errores al crear archivos

---

## 🌐 Método 2: Panel Visual (Generator)

PHPost incluye un panel de administración para crear secciones desde el navegador.

### Acceso

```
http://tu-dominio.com/generator/
```

> ⚠️ **Requisito:** Debes tener nivel de administrador (nivel 4) para acceder.

### Formulario

El panel contiene un formulario con los siguientes campos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| Nombre de la sección | Texto | Nombre de la nueva sección |
| Theme | Dropdown | Selecciona el theme destino |
| API | Checkbox | Generar endpoint de API |
| CSS | Checkbox | Generar hoja de estilos |
| JS | Checkbox | Generar script |

### Archivos generados

El panel muestra qué archivos se crearán:

**Archivos obligatorios (siempre se crean):**
- `src/Php/{nombre}.php` - Controlador de página
- `src/Class/c.{nombre}.php` - Clase de lógica de negocio
- `themes/{theme}/templates/t.{nombre}.tpl` - Plantilla Smarty

**Archivos opcionales (según selección):**
- `src/Api/api.{nombre}.php` - Endpoint de API
- `themes/{theme}/css/{nombre}.css` - Estilos de la sección
- `themes/{theme}/js/{nombre}.js` - Script de la sección

---

## 📁 Archivos generados (Detalle)

### 1. Controlador de página (`src/Php/{nombre}.php`)

```php
<?php
require('header.php');

Controller::page('{nombre}')->everybody();

// Lógica de la sección
$nombre = $ctx->get('nombre');

// Niveles de acceso:
// ->everybody()  - Todos (nivel 0)
// ->guest()      - Invitados (nivel 1)
// ->members()    - Miembros (nivel 2)
// ->moderator()  - Moderadores (nivel 3)
// ->admin()      - Administradores (nivel 4)

$ctx->exportLegacy();
require('footer.php');
```

### 2. Clase de negocio (`src/Class/c.{nombre}.php`)

```php
<?php
class ts{Nombre} {
    private $tsCore;
    private $tsUser;

    public function __construct(tsCore $tsCore, tsUser $tsUser) {
        $this->tsCore = $tsCore;
        $this->tsUser = $tsUser;
    }

    // Métodos de la sección
}
```

### 3. Plantilla Smarty (`themes/{theme}/templates/t.{nombre}.tpl`)

```smarty
{include file="sections/main_header.tpl"}

<div class="page-{nombre}">
    {* Contenido de la sección *}
</div>

{include file="sections/main_footer.tpl"}
```

### 4. Endpoint API (`src/Api/api.{nombre}.php`) - Opcional

```php
<?php
const ACTIONS = [
    'accion-ejemplo' => [
        'nivel' => 2,      // Nivel mínimo requerido
        'template' => false, // Sin template (respuesta JSON)
        'ajax' => true      // Solo peticiones AJAX
    ],
];

$action = $GLOBALS['action'];

if (isset(ACTIONS[$action])) {
    $config = ACTIONS[$action];

    if ($tsUser->setLevel($config['nivel'])) {
        // Lógica de la acción
        echo json_encode(['success' => true]);
    }
}
```

### 5. Hoja de estilos (`themes/{theme}/css/{nombre}.css`) - Opcional

```css
/* Estilos para la sección {nombre} */
.page-{nombre} {
    /* Estilos específicos */
}
```

### 6. Script (`themes/{theme}/js/{nombre}.js`) - Opcional

```javascript
(function($) {
    'use strict';

    // Código JavaScript para la sección {nombre}
    $(document).ready(function() {
        // Inicialización
    });

})(jQuery);
```

---

## 🔗 Cómo funciona el routing

PHPost usa un sistema de reescritura de URL basado en Apache (`.htaccess`).
Cuando accedes a `http://tu-dominio.com/{nombre}`, el sistema:

1. Busca si existe `src/Php/{nombre}.php`
2. Si existe, lo ejecuta como controlador de página
3. Si no existe, busca en la API (`src/Api/api.{nombre}.php`)
4. Si no encuentra nada, muestra un error 404

### Ejemplos de URLs

| URL | Archivo ejecutado |
|-----|-------------------|
| `/fotos` | `src/Php/fotos.php` |
| `/videos` | `src/Php/videos.php` |
| `/api/fotos-admin-borrar` | `src/Api/api.fotos.php` (acción `fotos-admin-borrar`) |

---

## 🎯 Mejores prácticas

### Nomenclatura de archivos

| Tipo | Prefijo | Ejemplo |
|------|---------|---------|
| Controlador | Ninguno | `src/Php/fotos.php` |
| Clase | `c.` | `src/Class/c.fotos.php` |
| Plantilla | `t.` | `themes/default/templates/t.fotos.tpl` |
| API | `api.` | `src/Api/api.fotos.php` |
| CSS | Ninguno | `themes/default/css/fotos.css` |
| JS | Ninguno | `themes/default/js/fotos.js` |

### Niveles de acceso en API

| Nivel | Constante | Descripción |
|-------|-----------|-------------|
| 0 | `everybody` | Todos (público) |
| 1 | `guest` | Invitados (no registrados) |
| 2 | `members` | Miembros registrados |
| 3 | `moderator` | Moderadores |
| 4 | `admin` | Administradores |

### Estructura de acciones en API

```php
const ACTIONS = [
    'seccion-ver' => [
        'nivel' => 0,        // Público
        'template' => true,  // Retorna HTML
        'ajax' => false      // Acepta peticiones normales
    ],
    'seccion-guardar' => [
        'nivel' => 2,        // Solo miembros
        'template' => false, // Retorna JSON
        'ajax' => true       // Solo AJAX
    ],
    'seccion-borrar' => [
        'nivel' => 4,        // Solo admin
        'template' => false,
        'ajax' => true
    ],
];
```

---

## ✅ Checklist post-creación

- [ ] El controlador tiene el nivel de acceso correcto
- [ ] La plantilla incluye `main_header.tpl` y `main_footer.tpl`
- [ ] Los estilos CSS usan la convención `.page-{nombre}`
- [ ] El JavaScript está envuelto en un IIFE
- [ ] Las acciones de API tienen los niveles correctos
- [ ] Probaste accediendo a la URL de la sección
- [ ] Verificaste que no hay errores en los logs (`/storage/logs/`)
