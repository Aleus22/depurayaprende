# 🛠️ DepuraYAprende — Guía Completa del Proyecto

> Plataforma web para aprender programación analizando y corrigiendo errores de código con IA.

---

## 📁 Estructura del Proyecto

```
TuSeudónimo_DepuraYAprende/
│
├── ADMINISTRADOR/
│   ├── ConfiguracionGeneral/
│   │   ├── conexion_bd.php            ← ⚠️ Conexión a MySQL (Singleton PDO)
│   │   ├── configuracion_seguridad.php ← Hash, CSRF, sesiones, roles
│   │   └── variables_entorno.env      ← 🔒 NUNCA subir a Git
│   ├── GestionUsuarios/
│   │   ├── ver_usuarios.php           ← Lista paginada con búsqueda
│   │   ├── agregar_usuario.php        ← Formulario con validación
│   │   ├── editar_usuario.php         ← Edición + cambio de contraseña
│   │   └── eliminar_usuario.php       ← Borrado en cascada con CSRF
│   ├── GestionBaseDeDatos/
│   │   ├── respaldo_completo.php      ← Genera .sql descargable
│   │   ├── restaurar_datos.php        ← Restaura desde archivo .sql
│   │   ├── consultas_personalizadas.php ← Solo SELECT, con ejemplos rápidos
│   │   └── estadisticas_bd.php        ← KPIs + tablas + crecimiento
│   ├── GestionContenido/
│   │   ├── agregar_leccion.php        ← Editor de lecciones con niveles
│   │   ├── editar_ejemplos.php        ← CRUD de biblioteca de errores
│   │   └── aprobar_analisis.php       ← Revisión de análisis IA pendientes
│   └── GestionPagos/
│       ├── ver_transacciones.php      ← Tabla con filtros + resumen $
│       └── cambiar_precios.php        ← Upsert de precios por plan
│
├── USUARIOS/
│   ├── UsuarioEstandar/   (Plan Gratis — 5 análisis/día)
│   │   ├── analizar_codigo.php        ← Envía a IA → guarda en historial
│   │   ├── ver_explicacion.php        ← Historial con detalle lateral
│   │   └── guardar_fragmento.php      ← Biblioteca personal (máx. 10)
│   └── UsuarioPremium/    (Plan Premium — sin límites)
│       ├── analisis_profundo.php      ← 7 secciones: errores, seguridad, refactor...
│       ├── generar_diagramas.php      ← Mermaid: flujo, clases, secuencia
│       ├── documentacion.php          ← PHPDoc, JSDoc, Python Docstrings, Markdown
│       └── historial_completo.php     ← Todos los análisis con filtros y búsqueda
│
├── MOTOR_INTELIGENTE/
│   ├── ProcesamientoCodigo/
│   │   ├── analizador_sintactico.php  ← php -l + patrones por lenguaje
│   │   └── analizador_logico.php      ← Score de calidad, duplicados, anidamiento
│   ├── buscador_errores.php           ← ⭐ Compara con BD de errores conocidos
│   └── generador_respuestas.php       ← Orquesta: local + lecciones BD + IA
│
├── BASES_DE_DATOS/
│   ├── estructura_principal.sql       ← 8 tablas + vistas + índices
│   ├── datos_iniciales.sql            ← Errores conocidos + lecciones + precios
│   └── Copias_de_Seguridad/           ← Backups generados automáticamente
│
└── INTERFAZ_WEB/
    ├── index.php                      ← Landing + Login
    ├── precios.php                    ← Planes con features desde BD
    ├── recursos.php                   ← Biblioteca paginada con filtros
    └── Componentes/
        ├── registro.php               ← Registro con selección de plan
        ├── logout.php                 ← Cierre seguro de sesión
        ├── recurso_detalle.php        ← Artículo completo con sidebar
        └── (nav.php, footer.php...)   ← Componentes reutilizables
```

---

## 🚀 Instalación Paso a Paso

### 1. Requisitos
- PHP 8.1 o superior
- MySQL 5.7+ / MariaDB 10.5+
- Servidor web: Apache, Nginx o PHP Built-in
- Extensiones PHP: `pdo`, `pdo_mysql`, `curl`, `mbstring`

### 2. Clonar / subir el proyecto
```bash
git clone https://github.com/tuusuario/depura-y-aprende.git
cd depura-y-aprende
```

### 3. Configurar la base de datos
```bash
# Crear la BD y las tablas
mysql -u root -p < BASES_DE_DATOS/estructura_principal.sql

# Cargar datos iniciales (errores conocidos, lecciones, precios)
mysql -u root -p depura_aprende_db < BASES_DE_DATOS/datos_iniciales.sql
```

### 4. Configurar variables de entorno
```bash
# Copiar la plantilla
cp ADMINISTRADOR/ConfiguracionGeneral/variables_entorno.env .env

# Editar con tus datos reales
nano ADMINISTRADOR/ConfiguracionGeneral/variables_entorno.env
```

Campos **obligatorios** a configurar:
```env
DB_HOST=localhost
DB_NOMBRE=depura_aprende_db
DB_USUARIO=tu_usuario
DB_PASSWORD=tu_password

# Al menos UNO de estos dos:
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...

SALT_EXTRA=una_cadena_aleatoria_larga
JWT_SECRET=otra_cadena_aleatoria_larga
```

### 5. Configurar el servidor web

**Apache** (`.htaccess`):
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php [L,QSA]
```

**PHP Built-in** (desarrollo):
```bash
php -S localhost:8000 -t INTERFAZ_WEB/
```

### 6. Cambiar la contraseña del admin

El usuario admin por defecto es `admin@depuraaprende.com`.  
Ve a **ADMINISTRADOR → GestionUsuarios → editar_usuario.php?id=1** y cambia la contraseña.

---

## 🔐 Seguridad implementada

| Medida | Dónde |
|---|---|
| Contraseñas con Argon2ID | `configuracion_seguridad.php` |
| Protección CSRF en todos los formularios | `generarCSRF()` / `validarCSRF()` |
| PDO con prepared statements | `conexion_bd.php` + todos los archivos |
| Bloqueo por fuerza bruta (5 intentos) | `intentos_login` tabla + `estaBloquado()` |
| Roles y planes verificados en cada página | `requiereAdmin()` / `requierePremium()` |
| XSS: escape con `htmlspecialchars()` | Toda salida a HTML |
| Variables sensibles en `.env` | Fuera del código fuente |
| Solo SELECT en consultas personalizadas | `consultas_personalizadas.php` |

---

## 🧠 Flujo de análisis de código

```
Usuario pega código
        │
        ▼
AnalizadorSintactico → Detecta errores rápidos (sin IA)
        │
        ▼
AnalizadorLogico → Score de calidad, duplicados, anidamiento
        │
        ▼
BuscadorErrores → Compara con tabla errores_conocidos en BD
        │
        ├── Si encuentra errores conocidos → Muestra solución directa
        │
        ▼
GeneradorRespuestas → Carga lecciones relevantes de la BD
        │
        ▼
API IA (Claude / OpenAI) → Análisis enriquecido con contexto
        │
        ▼
Respuesta final → Guarda en historial → Muestra al usuario
```

---

## 💡 Personalización

### Agregar un nuevo lenguaje
1. Edita `AnalizadorSintactico::detectarLenguaje()` con el nuevo patrón
2. Crea `analizarNuevoLenguaje()` en la misma clase
3. Agrega errores en `BASES_DE_DATOS/datos_iniciales.sql`

### Cambiar el modelo de IA
En `variables_entorno.env`:
```env
ANTHROPIC_MODEL=claude-opus-4-6      # Más potente
ANTHROPIC_MODEL=claude-haiku-4-5-20251001  # Más rápido y barato
```

### Agregar un nuevo tipo de análisis Premium
1. Crea el archivo en `USUARIOS/UsuarioPremium/`
2. Llama a `requierePremium()` al inicio
3. Usa `GeneradorRespuestas` con el nuevo tipo

---

## 📊 Tablas de la base de datos

| Tabla | Propósito |
|---|---|
| `usuarios` | Registro de usuarios con roles y planes |
| `intentos_login` | Control de fuerza bruta |
| `analisis` | Historial de todos los análisis |
| `fragmentos` | Código favorito guardado |
| `contenido` | Lecciones y artículos publicados |
| `errores_conocidos` | Base de conocimiento de errores |
| `pagos` | Historial de transacciones |
| `precios` | Configuración de planes y tarifas |
| `busquedas` | Estadísticas de uso |

---

## 📝 Licencia

MIT License — Libre para usar, modificar y distribuir.

---

*Construido con PHP 8+ · MySQL · Claude/OpenAI API · Mermaid.js*
