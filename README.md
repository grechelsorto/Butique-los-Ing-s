# Boutique Los Ing's — Sistema Web Integral

Sistema de gestión web para una boutique de moda, desarrollado como proyecto académico. Permite administrar el catálogo de prendas, el equipo de colaboradores, las cuentas de acceso y los proveedores, con un catálogo público visible sin inicio de sesión.

---

## Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Estructura | HTML5 semántico |
| Estilos | Tailwind CSS v3 (CDN) + hoja personalizada `style.css` |
| Lógica | JavaScript ES2020 (vanilla, sin frameworks) |
| Backend / BD | [Supabase](https://supabase.com) (PostgreSQL en la nube) |
| Íconos | Lucide Icons (CDN) |
| Fotografías IA | Supabase Edge Function `generar-fotos` → Google AI (Imagen API) |

---

## Estructura de carpetas

```
Butique/
├── index.html          # Catálogo público (sin login)
├── login.html          # Inicio de sesión
├── inventario.html     # Panel de gestión del catálogo de prendas
├── personal.html       # Panel de equipo y usuarios (solo Administrador)
├── proveedores.html    # Panel de proveedores
├── contacto.html       # Formulario de contacto público
├── app.js              # Toda la lógica del sistema (Supabase, roles, CRUD)
├── style.css           # Variables, neon theme, componentes globales
├── .gitignore          # Excluye node_modules y archivos locales
└── README.md           # Este archivo
```

---

## Tablas de Supabase

| Tabla | Propósito | Columnas principales |
|---|---|---|
| `productos` | Catálogo de prendas de la boutique | `id`, `nombre`, `cantidad`, `precio`, `imagenes` (JSONB), `creado_en` |
| `personal` | Empleados físicos de la boutique | `identidad` (PK — cédula), `nombres_apellidos`, `genero`, `telefono`, `direccion` |
| `usuarios` | Cuentas de acceso al sistema | `id`, `usuario`, `password`, `rol`, `identidad` (FK → personal) |
| `proveedores` | Empresas proveedoras | `codigo` (PK), `empresa`, `encargado`, `telefono`, `direccion`, `correo` |
| `mensajes_contacto` | Mensajes del formulario público | `id`, `nombre`, `correo`, `asunto`, `mensaje`, `fecha_envio` |

> La columna `imagenes` de `productos` almacena un arreglo JSON con las URLs de las fotografías generadas por IA.

---

## Roles y permisos

El sistema implementa **Control de Acceso Basado en Roles (RBAC)** mediante `sessionStorage`. Al iniciar sesión, el rol queda almacenado y cada página lo verifica antes de renderizar el contenido.

### Administrador (`admin`)

| Función | Permitido |
|---|---|
| Ver catálogo de prendas | ✅ |
| Agregar / editar / eliminar prendas | ✅ |
| Generar fotografías con IA | ✅ |
| Cargar productos de ejemplo | ✅ |
| Ver proveedores | ✅ |
| Agregar / editar / eliminar proveedores | ✅ |
| Ver equipo de colaboradores | ✅ |
| Registrar / eliminar colaboradores | ✅ |
| Ver cuentas de usuario | ✅ |
| Crear / eliminar cuentas de usuario | ✅ |
| Acceder a `personal.html` | ✅ |

### Encargado de Inventario (`encargado_inventario`) — Empleado

| Función | Permitido |
|---|---|
| Ver catálogo de prendas | ✅ |
| Agregar / editar / eliminar prendas | ✅ |
| Generar fotografías con IA | ✅ |
| Cargar productos de ejemplo | ✅ |
| Ver proveedores | ❌ (redirige) |
| Gestión de personal y usuarios | ❌ (redirige a login) |
| Acceder a `personal.html` | ❌ (redirige a `inventario.html`) |

### Encargado de Proveedores (`encargado_proveedores`) — Empleado

| Función | Permitido |
|---|---|
| Ver catálogo de prendas (solo lectura) | ✅ |
| Agregar / editar / eliminar prendas | ❌ (modo lectura) |
| Ver proveedores | ✅ |
| Agregar / editar / eliminar proveedores | ✅ |
| Gestión de personal y usuarios | ❌ (redirige a login) |

### Asesor de Moda (`asesor`) — Empleado

| Función | Permitido |
|---|---|
| Ver catálogo de prendas (solo lectura) | ✅ |
| Agregar / editar / eliminar prendas | ❌ (modo lectura) |
| Ver / gestionar proveedores | ❌ (redirige) |
| Gestión de personal y usuarios | ❌ (redirige a login) |

---

## Cómo ejecutar el proyecto

El proyecto es **100 % frontend** (HTML + CSS + JS). No requiere servidor local ni proceso de compilación.

### Opción A — Abrir directamente en el navegador

1. Clona o descarga el repositorio:
   ```bash
   git clone https://github.com/<usuario>/Butique.git
   cd Butique
   ```
2. Abre `index.html` en cualquier navegador moderno (Chrome, Edge, Firefox).

### Opción B — Live Server (recomendado para desarrollo)

1. Instala la extensión **Live Server** en VS Code.
2. Clic derecho sobre `index.html` → **Open with Live Server**.

### Credenciales de prueba

Las cuentas de acceso se gestionan desde el panel de Administrador (`personal.html`). Para el entorno de desarrollo, crea usuarios directamente en la tabla `usuarios` de Supabase con los roles deseados.

> **Nota de seguridad:** La clave almacenada en `app.js` (`SUPABASE_ANON_KEY`) es la **clave pública anónima** de Supabase. Es seguro que esté en el cliente. Las políticas de **Row Level Security (RLS)** del proyecto en Supabase controlan qué operaciones puede realizar cada visitante. La **Service Role Key** (clave privada con acceso total) **nunca debe incluirse en este repositorio**.

---

## Integrantes del equipo

| Nombre | Rol en el proyecto |
|---|---|
| _(Integrante 1)_ | Desarrollo frontend / HTML |
| _(Integrante 2)_ | Lógica JavaScript / Supabase |
| _(Integrante 3)_ | Estilos CSS / Diseño |
| _(Integrante 4)_ | Gestión de base de datos |

> Reemplaza los nombres con los integrantes reales del equipo antes de entregar.

---

## Licencia

Proyecto académico — Boutique Los Ing's © 2025. Todos los derechos reservados.
