PHPost incluye un sistema de migración para gestionar cambios en la base de datos
de forma segura y controlada. Las migraciones permiten versionar los cambios en el
esquema de la BD y aplicarlos de manera consistente.

---

## 📍 ¿Qué es una migración?

Una migración es un archivo PHP que contiene instrucciones SQL para modificar
la estructura de la base de datos (agregar tablas, columnas, índices, etc.).
Cada migración se ejecuta una sola vez y queda registrada en la tabla `w_migrations`.

---

## 📁 Estructura de directorios

```
/migration/
├── index.php           ← Panel web de administración
├── app.php             ← Bootstrap y conexión a BD
├── migrar.php          ← Ejecutor de migraciones
├── .htaccess           ← Seguridad (bloqueo de acceso directo)
└── data/               ← Archivos de migración
    ├── sessions.php    ← Ejemplo: agregar columnas de sesión
    └── varbinary.php   ← Ejemplo: convertir IPs a VARBINARY
```

---

## ✍️ Crear una nueva migración

### Paso 1: Crear el archivo

Crea un nuevo archivo PHP en `migration/data/` con un nombre descriptivo:

```
migration/data/mi-nueva-migracion.php
```

**Convención de nombres:** Usa snake_case descriptivo:
- `agregar_columna_avatar.php`
- `crear_tabla_notificaciones.php`
- `convertir_ips_ipv6.php`

### Paso 2: Estructura básica del archivo

```php
<?php
require __DIR__ . '/../app.php';

// Nombre único de la migración
$name = 'mi-nueva-migracion';

// Timestamp de ejecución
$time = time();

try {
    // =========================================
    // Tus consultas SQL aquí
    // =========================================

    // Ejemplo: Agregar una columna
    DB::query("ALTER TABLE u_miembros ADD COLUMN user_avatar_ext VARCHAR(10) DEFAULT NULL");

    // Ejemplo: Crear una tabla
    DB::query("CREATE TABLE IF NOT EXISTS w_notificaciones (
        not_id INT AUTO_INCREMENT PRIMARY KEY,
        not_user_id INT NOT NULL,
        not_type VARCHAR(50) NOT NULL,
        not_read TINYINT(1) DEFAULT 0,
        not_created_at INT NOT NULL,
        INDEX idx_user (not_user_id),
        INDEX idx_read (not_read)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4");

    // Ejemplo: Agregar un índice
    DB::query("ALTER TABLE u_miembros ADD INDEX idx_email (user_email)");

    // =========================================
    // Registrar la migración como ejecutada
    // =========================================
    DB::insert('w_migrations', [
        'migration' => $name,
        'executed_at' => $time
    ]);

    echo json_encode([
        'success' => true,
        'message' => "Migración '$name' ejecutada correctamente"
    ]);

} catch (Exception $e) {
    echo json_encode([
        'success' => false,
        'message' => "Error: " . $e->getMessage()
    ]);
}
```

---

## 🔍 Verificar si una migración ya se ejecutó

Para evitar errores al ejecutar migraciones que modifican estructura existente,
verifica primero si la columna o tabla ya existe:

```php
<?php
require __DIR__ . '/../app.php';

$name = 'agregar_columna_segura';
$time = time();

try {
    // Verificar si la columna ya existe
    $columnExists = DB::value(
        "SELECT COUNT(*) FROM INFORMATION_SCHEMA.COLUMNS 
         WHERE TABLE_SCHEMA = DATABASE() 
         AND TABLE_NAME = 'u_miembros' 
         AND COLUMN_NAME = 'user_nueva_columna'"
    );

    if (!$columnExists) {
        // Solo ejecutar si la columna no existe
        DB::query("ALTER TABLE u_miembros ADD COLUMN user_nueva_columna VARCHAR(255) DEFAULT NULL");
        
        DB::insert('w_migrations', [
            'migration' => $name,
            'executed_at' => $time
        ]);

        echo json_encode([
            'success' => true,
            'message' => "Columna agregada correctamente"
        ]);
    } else {
        echo json_encode([
            'success' => true,
            'message' => "La columna ya existe, migración omitida"
        ]);
    }

} catch (Exception $e) {
    echo json_encode([
        'success' => false,
        'message' => "Error: " . $e->getMessage()
    ]);
}
```

---

## 🖥️ Ejecutar migraciones

### Método 1: Panel Web

1. Accede a `http://tu-dominio.com/migration/`
2. El panel muestra un dashboard con:
   - **Total de migraciones**
   - **Ejecutadas**
   - **Pendientes**
3. En la tabla, cada migración tiene un estado:
   - ✅ **Ejecutada** (verde)
   - ⏳ **Pendiente** (amarillo)
4. Haz clic en **"Ejecutar"** junto a la migración pendiente

### Método 2: Petición POST

También puedes ejecutar migraciones mediante peticiones HTTP:

```bash
# Ejecutar la siguiente migración pendiente
curl -X POST http://tu-dominio.com/migration/migrar.php

# Ejecutar una migración específica
curl -X POST http://tu-dominio.com/migration/migrar.php \
  -d "migration=mi-nueva-migracion"
```

---

## 📊 Tabla de seguimiento

Las migraciones se registran en la tabla `w_migrations`:

```sql
CREATE TABLE w_migrations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    migration VARCHAR(255) NOT NULL,
    executed_at INT NOT NULL,
    UNIQUE KEY unique_migration (migration)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | INT | ID autoincremental |
| `migration` | VARCHAR(255) | Nombre único de la migración |
| `executed_at` | INT | Timestamp Unix de ejecución |

---

## Tipos de migraciones comunes

### Agregar columna

```php
DB::query("ALTER TABLE tabla ADD COLUMN columna TIPO DEFAULT valor");
```

### Eliminar columna

```php
DB::query("ALTER TABLE tabla DROP COLUMN columna");
```

### Modificar columna

```php
DB::query("ALTER TABLE tabla MODIFY COLUMN columna NUEVO_TIPO");
```

### Renombrar columna

```php
DB::query("ALTER TABLE tabla CHANGE COLUMN vieja_nueva nueva_columna TIPO");
```

### Agregar índice

```php
DB::query("ALTER TABLE tabla ADD INDEX idx_nombre (columna)");
```

### Eliminar índice

```php
DB::query("ALTER TABLE tabla DROP INDEX idx_nombre");
```

### Crear tabla

```php
DB::query("CREATE TABLE IF NOT EXISTS nueva_tabla (
    id INT AUTO_INCREMENT PRIMARY KEY,
    columna1 VARCHAR(255) NOT NULL,
    columna2 INT DEFAULT 0,
    created_at INT NOT NULL,
    INDEX idx_columna1 (columna1)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4");
```

### Eliminar tabla

```php
DB::query("DROP TABLE IF EXISTS tabla_a_eliminar");
```

---

## ⚠️ Buenas prácticas

1. **Nombres descriptivos**: Usa nombres que describan claramente qué hace la migración
2. **Una migración por cambio**: No agrupes múltiples cambios no relacionados
3. **Verifica existencia**: Siempre verifica si la columna/tabla ya existe antes de crearla
4. **Usa transacciones**: Para migraciones complejas, usa transacciones de BD
5. **Prueba primero**: Ejecuta en un entorno de desarrollo antes de producción
6. **Backup**: Siempre haz backup de la BD antes de ejecutar migraciones en producción

---

## 🔧 Ejemplo completo: Crear tabla de notificaciones

```php
<?php
require __DIR__ . '/../app.php';

$name = 'crear_tabla_notificaciones';
$time = time();

try {
    // Verificar si la tabla ya existe
    $tableExists = DB::value(
        "SELECT COUNT(*) FROM INFORMATION_SCHEMA.TABLES 
         WHERE TABLE_SCHEMA = DATABASE() 
         AND TABLE_NAME = 'w_notificaciones'"
    );

    if (!$tableExists) {
        DB::query("CREATE TABLE w_notificaciones (
            not_id INT AUTO_INCREMENT PRIMARY KEY,
            not_user_id INT NOT NULL,
            not_from_user_id INT DEFAULT NULL,
            not_type ENUM('like', 'comment', 'follow', 'mention', 'system') NOT NULL,
            not_title VARCHAR(255) NOT NULL,
            not_message TEXT,
            not_link VARCHAR(500) DEFAULT NULL,
            not_read TINYINT(1) DEFAULT 0,
            not_created_at INT NOT NULL,
            INDEX idx_user (not_user_id),
            INDEX idx_read (not_read),
            INDEX idx_type (not_type),
            FOREIGN KEY (not_user_id) REFERENCES u_miembros(user_id) ON DELETE CASCADE
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4");

        DB::insert('w_migrations', [
            'migration' => $name,
            'executed_at' => $time
        ]);

        echo json_encode([
            'success' => true,
            'message' => 'Tabla de notificaciones creada correctamente'
        ]);
    } else {
        echo json_encode([
            'success' => true,
            'message' => 'La tabla ya existe, migración omitida'
        ]);
    }

} catch (Exception $e) {
    echo json_encode([
        'success' => false,
        'message' => 'Error: ' . $e->getMessage()
    ]);
}
```

---

## ✅ Checklist de migraciones

- [ ] El archivo está en `migration/data/`
- [ ] El nombre es único y descriptivo
- [ ] Se verifica si la estructura ya existe
- [ ] Las consultas SQL son correctas
- [ ] La migración se registra en `w_migrations`
- [ ] Se retorna JSON con `success` y `message`
- [ ] Se probó en entorno de desarrollo
