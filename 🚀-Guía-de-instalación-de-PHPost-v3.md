Instalar tu comunidad no es solo "subir y hacer clic". Para que tu sitio sea estable, rápido y seguro desde el primer segundo, sigue estos pasos optimizados.

---

## Requisitos Previos (Checklist)

Antes de empezar, asegúrate de tener:

- **Base de Datos MySQL:** Nombre, usuario y contraseña con privilegios totales
- **Google reCaptcha v3:** Clave de sitio y clave secreta (vital para frenar el spam)
- **Credenciales SMTP:** Datos de PHPMailer (opcional, pero obligatorio si quieres seriedad)

---

## Preparación del Entorno (Permisos de Escritura)

El instalador intentará crear la estructura necesaria, pero para evitar bloqueos en el asistente, es una **buena práctica** preparar el directorio `storage` manualmente si el script no tiene permisos de escritura en la raíz.

### 1. Estructura de Almacenamiento

Si no existen, crea la carpeta `storage` en la raíz y dentro de ella las siguientes:

| Carpeta | Propósito |
|---------|-----------|
| `/storage/avatar` | Fotos de perfil |
| `/storage/cache` | Rendimiento del sistema |
| `/storage/logs` | Registro de errores |
| `/storage/uploads` | Archivos y adjuntos |

> **Nota de Seguridad:** Aplica permiso `0777` a estas carpetas para que el motor de PHPost pueda escribir en ellas. Para el resto de carpetas del sitio, mantén el estándar seguro de `0755`.

### 2. Archivos de Configuración

El instalador escribirá tus credenciales aquí. Asegúrate de que tengan permisos de escritura (`0666` o `0777` temporalmente):

- `/config/Config.Application.php`
- `/config/Config.Mailer.php`

---

## Proceso de Instalación Paso a Paso

Una vez dentro del instalador (`http://tu-dominio.com/install/`), seguí estos pasos:

| Paso | Nombre | Descripción |
|------|--------|-------------|
| 1 | **Verificación** | El sistema chequea si tu servidor cumple los requisitos (PHP version, extensiones, etc.). Si algo falla, ahí te lo dice. |
| 2 | **Base de Datos** | Ingresá los datos de tu MySQL. El sistema probará la conexión en tiempo real. |
| 3 | **Datos del Sitio** | Poné el nombre de tu comunidad y la URL. |
| 4 | **Cuenta Admin** | Creá tu usuario administrador. Usá una contraseña fuerte. |
| 5 | **Finalización** | El sistema creará todas las tablas y los datos iniciales. |

---

## Post-Instalación (Seguridad)

Una vez que el instalador termina, es **imperativo** que hagas lo siguiente:

1. **Eliminar la carpeta `/install/`:** Por tu seguridad, el instalador te bloqueará el acceso después de la instalación, pero es tu responsabilidad borrar esta carpeta del servidor.

2. **Restaurar permisos:** Cambiá los permisos de los archivos de configuración a un nivel seguro (`0644`).

---

## Después de Instalar

PHPost viene con una configuración por defecto lista para funcionar. Sin embargo, te recomendamos revisar:

- **Panel de Administración:** Accedé con tu cuenta de admin para configurar ajustes avanzados.
- **SMTP:** Si configuraste PHPMailer, realizá una prueba de envío de correo desde el panel.
- **reCaptcha v3:** Verificá que el sistema esté detectando la clave en el formulario de registro.

---

¡Listo! Tu comunidad PHPost está en funcionamiento.
