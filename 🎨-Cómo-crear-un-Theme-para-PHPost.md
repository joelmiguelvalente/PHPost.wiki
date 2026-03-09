PHPost usa **Smarty** como motor de plantillas, lo que significa que los themes
son carpetas con archivos `.tpl`, hojas de estilo, scripts y recursos propios.
Esta guía te lleva desde cero hasta tener un theme funcional.

---

## 📁 Estructura de carpetas

Tu theme debe vivir dentro de `/themes/` con la siguiente estructura:
```
/themes/mi-theme/
├── estilo.css          ← obligatorio, es el manifiesto del theme
├── css/                ← hojas de estilo propias del theme
├── js/                 ← scripts propios del theme
└── images/             ← imágenes propias del theme
```

---

## 🗂️ El archivo `estilo.css` (manifiesto)

Para que PHPost reconozca tu theme, el archivo `estilo.css` **debe existir**
en la raíz de la carpeta del theme y comenzar con este bloque de comentario:
```css
/**
 * @name  Nombre del Theme
 * @path  nombre-del-theme
 * @copy  Tu Nombre
 * @link  https://github.com/tu-usuario/tu-theme
*/
```

| Campo   | Descripción |
|---------|-------------|
| `@name` | Nombre legible del theme, puede tener espacios |
| `@path` | Nombre de la carpeta, **sin espacios** |
| `@copy` | Autor o equipo creador |
| `@link` | Repositorio u otro enlace de referencia |

> ⚠️ Si este comentario no existe o está mal formado, el theme no será reconocido por el sistema.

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
- [ ] Existe `estilo.css` con el bloque `@name`, `@path`, `@copy`, `@link`
- [ ] El valor de `@path` coincide exactamente con el nombre de la carpeta
- [ ] El `{meta}` está configurado en el `<head>` del template principal
- [ ] Probaste en distintas resoluciones (mobile, tablet, desktop)
- [ ] Verificaste que no hay rutas absolutas hardcodeadas (usá siempre `{$tsRoutes.*}`)