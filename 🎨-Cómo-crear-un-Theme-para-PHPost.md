PHPost usa **Smarty** como motor de plantillas, lo que significa que los themes
son carpetas con archivos `.tpl`, hojas de estilo, scripts y recursos propios.
Esta guía te lleva desde cero hasta tener un theme funcional.

---

## 📁 Estructura de carpetas

Tu theme debe vivir dentro de `/themes/` con la siguiente estructura:
```
/themes/mi-theme/
├── info.theme           ← manifiesto del theme (obligatorio)
├── screen.png           ← captura del theme (obligatoria)
├── estilo.css           ← estilos globales del theme
├── phpost.css           ← estilos base del sistema
├── extras.css           ← estilos adicionales
├── css/                 ← hojas de estilo por sección
│   ├── home.css
│   ├── posts.css
│   ├── perfil.css
│   └── ...
├── js/                  ← scripts por sección
│   ├── home.js
│   ├── posts.js
│   ├── perfil.js
│   └── ...
├── images/              ← imágenes del theme
│   ├── icons/
│   ├── backgrounds/
│   └── ...
└── templates/           ← plantillas Smarty
    ├── t.home.tpl       ← plantilla principal de cada sección
    ├── t.posts.tpl
    ├── t.perfil.tpl
    ├── sections/        ← header, footer, menú
    │   ├── main_header.tpl
    │   ├── main_footer.tpl
    │   └── head_menu.tpl
    └── modules/         ← módulos reutilizables
        ├── posts/
        ├── perfil/
        └── ...
```

---

## 🗂️ El archivo `info.theme` (manifiesto)

Para que PHPost reconozca tu theme, **debe existir** un archivo `info.theme`
en la raíz de la carpeta del theme con el siguiente formato:

```ini
# Comentarios (opcional)
NAME: Mi Theme
PATH: mi-theme
SCREENSHOT: screen.png
AUTHOR: Tu Nombre
VERSION: v1.0
DESCRIPTION: Descripción breve de tu theme
GITHUB: tu-usuario/tu-repo
LINK: https://tu-sitio.com
DEMO: https://demo.tu-sitio.com
```

### Claves requeridas

| Clave | Descripción | Ejemplo |
|-------|-------------|---------|
| `NAME` | Nombre legible del theme (puede tener espacios) | `Mi Theme Personalizado` |
| `PATH` | Nombre de la carpeta, **sin espacios ni tildes** | `mi-theme` |
| `SCREENSHOT` | Nombre del archivo de captura (debe existir) | `screen.png` |
| `AUTHOR` | Autor o equipo creador | `Tu Nombre` |
| `VERSION` | Versión del theme | `v1.0` |

### Claves opcionales

| Clave | Descripción | Ejemplo |
|-------|-------------|---------|
| `DESCRIPTION` | Descripción breve del theme | `Un theme moderno y oscuro` |
| `LINK` | URL del sitio o demo | `https://tu-sitio.com` |
| `GITHUB` | Repositorio GitHub | `tu-usuario/tu-repo` |
| `DEMO` | URL de demostración | `https://demo.tu-sitio.com` |

> ⚠️ **Importante:** El valor de `PATH` debe coincidir **exactamente** con el nombre de la carpeta del theme.

### Ejemplo completo

```ini
NAME: Dark Mode
PATH: dark-mode
SCREENSHOT: screenshot.png
AUTHOR: PHPost Team
VERSION: v1.0
DESCRIPTION: Theme oscuro con acentos de color
GITHUB: phpost/dark-theme
LINK: https://phpost.example.com
DEMO: https://dark.phpost.example.com
```

---

## 🏷️ Configurar los meta tags (`{meta}`)

El plugin `{meta}` genera automáticamente los meta tags básicos, Open Graph,
Twitter Cards y JSON-LD. Úsalo en el `<head>` de tu template principal:
```smarty
{meta
   description="Descubre nuestra plataforma completamente renovada."
   url=$tsRoutes.canonical
   favicon_name="main-#.png"
   favicon_path="{$tsRoutes.assets.images}/phpost"
   favicon_sizes=[16, 32, 64]
   image="{$tsRoutes.assets.images}/phpost/banner-social.png"
   og=true
   twitter=true
   json_ld=true
   keywords="php, smarty, comunidad, link sharing"
   data=[
      'robots' => 'index,follow',
      'generator' => 'TuNombre'
   ]
}
```

### Parámetros disponibles

| Parámetro | Tipo | Por defecto | Descripción |
|-----------|------|-------------|-------------|
| `description` | string | — | Descripción de la página |
| `url` | string | URL actual | URL canónica |
| `image` | string | — | Imagen para redes sociales (1200×630 recomendado) |
| `favicon_name` | string | `favicon-#.png` | Nombre del favicon, `#` se reemplaza por el tamaño |
| `favicon_path` | string | `/images/favicon/` | Ruta a los favicons |
| `favicon_sizes` | array | `[16,32,64,128,512]` | Tamaños a generar |
| `og` | bool | `true` | Incluir Open Graph |
| `twitter` | bool | `false` | Incluir Twitter Cards |
| `json_ld` | bool | `false` | Incluir JSON-LD estructurado |
| `keywords` | string | — | Palabras clave separadas por coma |
| `data` | array | — | Meta tags personalizados adicionales |

---

## 🌐 Variables globales disponibles

Estas variables están disponibles en todos los templates:

### URLs del sitio

| Variable | Equivalente | Descripción |
|----------|-------------|-------------|
| `{$tsRoutes.url}` | `{$tsConfig.url}` | URL raíz del sitio |
| `{$tsRoutes.canonical}` | — | URL canónica de la página actual |

### Rutas de assets globales (`/assets/`)

| Variable | Ruta real | Uso típico |
|----------|-----------|------------|
| `{$tsRoutes.assets.css}` | `/assets/css` | CSS compartido entre todos los themes |
| `{$tsRoutes.assets.js}` | `/assets/js` | JS compartido entre todos los themes |
| `{$tsRoutes.assets.images}` | `/assets/images` | Imágenes globales del sistema |

### Rutas del theme activo (`/themes/{@path}/`)

| Variable | Ruta real | Uso típico |
|----------|-----------|------------|
| `{$tsRoutes.tema.css}` | `/themes/mi-theme/css` | CSS exclusivo de tu theme |
| `{$tsRoutes.tema.js}` | `/themes/mi-theme/js` | JS exclusivo de tu theme |
| `{$tsRoutes.tema.images}` | `/themes/mi-theme/images` | Imágenes exclusivas de tu theme |

> 💡 Preferí siempre `{$tsRoutes.tema.*}` para recursos propios de tu theme
> y `{$tsRoutes.assets.*}` para funcionalidades del core que necesitás reutilizar.

---

## 📦 Cargar CSS y JS (`{load}`)

El plugin `{load}` resuelve automáticamente las rutas, dependencias y
el orden de carga. Buscará el archivo primero en tu theme y luego en `/assets/`.

### Cargar un solo archivo
```smarty
{load file='estilo' type="css" cache=true}
{load file='main' type="js" cache=true}
```

### Cargar varios archivos a la vez
```smarty
{load file=['estilo','phpost','extras','dialog',$tsPage] type="css" cache=true}
{load file=['app','cuenta','perfil'] type="js" cache=true}
```

### Parámetro `cache`

| Valor | Comportamiento |
|-------|----------------|
| `cache=true` | Agrega `?t=timestamp` para forzar recarga (ideal en desarrollo) |
| Sin `cache` | No agrega parámetro (ideal en producción) |

### Dependencias automáticas

Algunos archivos cargan dependencias adicionales de forma automática,
no necesitás declararlas manualmente:

| Archivo | Dependencias que agrega |
|---------|------------------------|
| `cuenta` | `croppr.min`, `upload.avatar` |
| `agregar` | `wysibb` |
| `posts` | `denuncias`, `wysibb` |
| `perfil` | `denuncias`, `bloquear` |

---

## ✅ Checklist para publicar tu theme

- [ ] La carpeta está en `/themes/nombre-del-theme/`
- [ ] Existe `info.theme` con todas las claves requeridas (NAME, PATH, SCREENSHOT, AUTHOR, VERSION)
- [ ] El valor de `PATH` coincide exactamente con el nombre de la carpeta
- [ ] Existe un archivo de screenshot (SCREENSHOT) en la carpeta del theme
- [ ] El `{meta}` está configurado en el `<head>` del template principal
- [ ] Probaste en distintas resoluciones (mobile, tablet, desktop)
- [ ] Verificaste que no hay rutas absolutas hardcodeadas (usá siempre `{$tsRoutes.*}`)
