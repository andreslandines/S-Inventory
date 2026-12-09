# 📦 S-INVENTORY - GESTOR DE INVENTARIO INTELIGENTE

APLICACIÓN MÓVIL PARA GESTIONAR PRODUCTOS, FECHAS DE VENCIMIENTO Y REGISTRO DE VENTAS DE UNA TIENDA RURAL, DESARROLLADA CON UNA EXCELENTE TECNOLOGÍA

## 📲 Descargar la App (Android)

El APK se compila automáticamente con **GitHub Actions** cada vez que se publica una versión (tag `v*`).

**Enlace directo a la última versión (siempre el mismo):**
<https://github.com/andreslandines/S-Inventory/releases/latest/download/S-Inventory.apk>

**QR de instalación:** escanéalo con la cámara del celular; abre la página del release y ahí descargas el APK.

<img src="docs/qr-instalacion.png" alt="QR para descargar el APK de S-Inventory" width="240" />

1. Escanea el QR (o abre el enlace) desde el celular.
2. En la página del release toca el archivo `.apk` para descargarlo.
3. Permite la instalación desde "orígenes desconocidos" e instala la app.

> Descarga directa del archivo (sin pasar por la página del release):
> <https://github.com/andreslandines/S-Inventory/releases/latest/download/S-Inventory.apk>

> El APK se firma con la clave de depuración (debug). Para publicar en Play Store o actualizar sin desinstalar, se debe configurar un keystore de release.

### 🚀 Publicar una nueva versión

```bash
git tag v0.1.0
git push origin v0.1.0
```

GitHub compilará el APK y lo adjuntará al Release automáticamente. Se suben dos archivos: `S-Inventory-vX.Y.Z.apk` (histórico) y `S-Inventory.apk` (nombre fijo que usa el QR, no cambia entre versiones).

## 🛠 Stack Tecnológico

El proyecto utiliza una arquitectura moderna basada en un cliente móvil, un servidor backend y una base de datos en la nube, integrando las siguientes tecnologías:

- **Node.js + Express** (backend)
- **Supabase** (base de datos en la nube)
- **Flutter** (frontend)
- **JWT** para el manejo de sesiones

## 🚀 Características del Proyecto

### 🔒 1. Autenticación y Seguridad

- **Registro e Inicio de Sesión**: Autenticación segura para usuarios administrativos mediante tokens (JWT).
- **Control de Acceso Basado en Roles** (RBAC): Vistas y permisos solo para el perfil Administrador.

- **Protección de Rutas**: Middlewares en el backend para restringir el acceso a endpoints sensibles según el rol.

- **Gestión de Sesión**: Cierre de sesión seguro y expiración automática de credenciales.



### 📝 2. Panel Administrativo (Gestión de la Tienda)

- **CRUD de Productos**: Creación, actualización y desactivación de productos diversos.
- **Gestión de Categorías**: Organización de los productos (Comida, ropa, útiles, decoración, etc.).
- **Control de Inventario**: Gestión en tiempo real de precios, disponibilidad de cualquier producto.



### 👤 3. Catálogo Privado (Experiencia del Cliente con su inventario)

- **Navegación Interactiva**: Exploración por categorías de productos con diseño ágil e intuitivo.

- **Búsqueda Dinámica**: Filtro en tiempo real por nombre de producto, productos por vencer y productos ingresados recientemente.

- **Detalle del Producto**: Vista individual con fotos, características del producto, precios y fechas.



### 💵 4. Registro de Ventas

- **Gestión de Órdenes**: Generación de historial de productos vendidos.



## ⚙️ Instalación y Configuración

1. **Clonar el repositorio**
   - `git clone https://github.com/andreslandines/S-Inventory.git`
   - Instalación de Node
   - `npm install`
   - Instalar librería de Node Express
   - Instalar librería de Supabase

2. **Ejecutar el Servidor**
   - `npm run dev`



## 📁 Estructura del Proyecto

```text
S-Inventory/
├── backend/
│   ├── config/              # Config de Cloudinary y Supabase
│   ├── controllers/        # Lógica de cada recurso
│   ├── middlewares/       # Protección de rutas y auth
│   ├── models/            # Modelos de datos
│   ├── routes/           # Definición de rutas API
│   ├── utils/            # Envío de emails
│   └── index.js          # Punto de entrada del backend
└── frontend/
    └── s_inventory/      # App Flutter
        ├── lib/
        │   └── main.dart  # Código principal
        ├── android/        # Build de Android
        ├── ios/            # Build de iOS
        ├── web/            # Build de Web
        ├── linux/         # Build de Linux
        ├── macos/         # Build de macOS
        ├── windows/       # Build de Windows
        └── pubspec.yaml    # Dependencias de Flutter
```

---

## 👥 Autores

- **Andrés Felipe Landines Cardoso**
  - Aprendiz del SENA en Análisis y Desarrollo de Software
- **Dana Sofia Montoya Tovar**
  - Aprendiz del SENA en Análisis y Desarrollo de Software