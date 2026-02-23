# 🏗️ Halcon — Sistema de Gestión de Pedidos

> Aplicación web para la automatización de procesos internos de **Halcon**, distribuidora de materiales de construcción.  
> Permite a los clientes consultar el estatus de sus pedidos y al personal interno gestionar el ciclo de vida completo de cada orden.

---

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Roles y Permisos](#-roles-y-permisos)
- [Ciclo de Vida del Pedido](#-ciclo-de-vida-del-pedido)
- [Tecnologías](#-tecnologías)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Instalación](#-instalación)
- [Variables de Entorno](#-variables-de-entorno)
- [Uso](#-uso)
- [Diagramas](#-diagramas)
- [Base de Datos](#-base-de-datos)
- [Metodología](#-metodología)
- [Contribución](#-contribución)

---

## 📦 Descripción General

Halcon es una plataforma web con dos vistas principales:

| Vista | Acceso | Descripción |
|---|---|---|
| **Consulta pública** | Clientes | Ingresa número de cliente + número de factura para ver el estatus y, si aplica, la foto de evidencia de entrega |
| **Dashboard interno** | Empleados | Gestión completa de pedidos según el rol del usuario autenticado |

---

## 👥 Roles y Permisos

| Rol | Descripción | Permisos Clave |
|---|---|---|
| **Admin** | Usuario por defecto del sistema | Crear usuarios, asignar roles, ver/restaurar pedidos eliminados |
| **Ventas** | Toma pedidos de clientes | Crear, editar y eliminar pedidos (lógico) |
| **Almacén** | Gestiona inventario y preparación | Cambiar estatus a *En Proceso* y *En Ruta* |
| **Compras** | Adquiere material faltante | Gestionar órdenes a proveedores externos |
| **Reparto** | Distribuye pedidos | Subir fotos de carga y entrega, marcar como *Entregado* |

> ⚠️ Los clientes **no se registran** en el sistema. Solo consultan externamente.

---

## 🔄 Ciclo de Vida del Pedido

```mermaid
flowchart LR
    A([🟡 Ordenado]) --> B([🔵 En Proceso]) --> C([🟠 En Ruta]) --> D([🟢 Entregado])
```

| Estatus | Responsable | Condición |
|---|---|---|
| **Ordenado** | Ventas | Al registrar el pedido en el sistema |
| **En Proceso** | Almacén | Al tomar el pedido y comenzar la preparación |
| **En Ruta** | Almacén | Al cargar la unidad con el carrier |
| **Entregado** | Reparto | Al subir foto de evidencia y confirmar entrega |

---

## 🛠️ Tecnologías

> *(Adapta esta sección al stack que elijas para el proyecto)*

**Frontend**
- React.js / Vue.js
- TailwindCSS
- Axios

**Backend**
- Node.js + Express *o* Laravel (PHP)
- JWT para autenticación
- Multer / Cloudinary para upload de fotos

**Base de Datos**
- MySQL / MariaDB
- ORM: Sequelize *o* Eloquent

**DevOps**
- GitHub Actions (CI)
- Docker (opcional)

---

## 📁 Estructura del Proyecto

```
halcon-orders-app/
├── client/                  # Frontend
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       │   ├── OrderLookup.jsx      # Vista pública del cliente
│       │   ├── Dashboard.jsx        # Dashboard interno
│       │   ├── OrdersList.jsx       # Listado con filtros
│       │   ├── OrderDetail.jsx      # Detalle y edición
│       │   └── DeletedOrders.jsx    # Papelera de pedidos
│       ├── context/
│       └── services/
├── server/                  # Backend
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── ordersController.js
│   │   ├── photosController.js
│   │   └── usersController.js
│   ├── middlewares/
│   │   ├── auth.js              # Verifica JWT
│   │   └── checkRole.js         # Control de acceso por rol
│   ├── models/
│   │   ├── Role.js
│   │   ├── User.js
│   │   ├── Order.js
│   │   ├── Photo.js
│   │   └── StatusLog.js
│   ├── routes/
│   └── uploads/                 # Fotos subidas localmente
├── database/
│   ├── schema.sql               # Creación de tablas
│   └── seed.sql                 # Usuario admin por defecto
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

---

## 🚀 Instalación

### Prerrequisitos

- Node.js >= 18
- MySQL >= 8.0
- npm o yarn

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/halcon-orders-app.git
cd halcon-orders-app

# 2. Instalar dependencias del backend
cd server
npm install

# 3. Instalar dependencias del frontend
cd ../client
npm install

# 4. Configurar variables de entorno
cp .env.example .env
# Edita el archivo .env con tus valores

# 5. Crear la base de datos
mysql -u root -p < database/schema.sql
mysql -u root -p halcon_db < database/seed.sql

# 6. Iniciar en desarrollo
# Terminal 1 — backend
cd server && npm run dev

# Terminal 2 — frontend
cd client && npm run dev
```

La app estará disponible en `http://localhost:5173` (frontend) y `http://localhost:3000` (API).

---

## 🔐 Variables de Entorno

Crea un archivo `.env` en la raíz de `/server` basado en `.env.example`:

```env
# Base de Datos
DB_HOST=localhost
DB_PORT=3306
DB_NAME=halcon_db
DB_USER=root
DB_PASSWORD=tu_password

# JWT
JWT_SECRET=tu_clave_secreta_muy_larga
JWT_EXPIRES_IN=8h

# Servidor
PORT=3000
NODE_ENV=development

# Almacenamiento de fotos (local o Cloudinary)
UPLOAD_MODE=local               # local | cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

> 🔒 **Nunca subas tu `.env` al repositorio.** Está incluido en `.gitignore`.

---

## 💻 Uso

### Usuario Admin por defecto

Al ejecutar el seed, se crea el siguiente usuario inicial:

```
Usuario: admin
Contraseña: Admin1234!
```

> Cambia la contraseña inmediatamente después del primer inicio de sesión.

### Endpoints principales de la API

| Método | Endpoint | Descripción | Rol requerido |
|---|---|---|---|
| `GET` | `/api/orders/lookup` | Consulta pública por cliente + factura | Público |
| `POST` | `/api/auth/login` | Inicio de sesión | Público |
| `GET` | `/api/orders` | Listado de pedidos con filtros | Todos |
| `POST` | `/api/orders` | Crear pedido | Ventas |
| `PATCH` | `/api/orders/:id/status` | Cambiar estatus | Almacén / Reparto |
| `POST` | `/api/orders/:id/photos` | Subir foto | Reparto |
| `DELETE` | `/api/orders/:id` | Eliminación lógica | Ventas / Admin |
| `PATCH` | `/api/orders/:id/restore` | Restaurar pedido | Admin |
| `GET` | `/api/users` | Listar usuarios | Admin |
| `POST` | `/api/users` | Crear usuario | Admin |

---

## 📊 Diagramas

### BPMN — Ciclo de Vida del Pedido

```mermaid
flowchart LR
    subgraph Cliente
        C1([Cliente llama\na ordenar])
    end
    subgraph Ventas
        S1[Registra pedido\nen el sistema]
        S2([Estado: Ordenado])
    end
    subgraph Almacén
        W1[Revisa pedido]
        W2([Estado: En Proceso])
        W3{¿Material\nen stock?}
        W4[Reúne materiales]
        W5[Carga unidad\ncon carrier]
        W6([Estado: En Ruta])
    end
    subgraph Compras
        P1[Solicita a\nproveedor externo]
    end
    subgraph Reparto
        R1[Sube foto\nunidad cargada]
        R2[Entrega materiales\nal cliente]
        R3[Sube foto\nevidencia de entrega]
        R4([Estado: Entregado])
    end

    C1 --> S1 --> S2 --> W1 --> W2 --> W3
    W3 -- Sí --> W4
    W3 -- No --> P1 --> W4
    W4 --> W5 --> W6 --> R1 --> R2 --> R3 --> R4
```

### Diagrama de Clases

```mermaid
classDiagram
    class Role {
        +Int id
        +String name
        +String description
        +getPermissions()
    }
    class User {
        +Int id
        +Int role_id
        +String username
        +String password_hash
        +String email
        +String full_name
        +Boolean is_active
        +DateTime created_at
        +login()
        +logout()
        +changePassword()
    }
    class Order {
        +Int id
        +Int created_by
        +String invoice_number
        +String customer_number
        +String customer_name
        +String rfc
        +Text fiscal_address
        +Text delivery_address
        +DateTime order_date
        +Text notes
        +Enum status
        +Boolean is_deleted
        +DateTime deleted_at
        +create()
        +updateStatus()
        +softDelete()
        +restore()
    }
    class Photo {
        +Int id
        +Int order_id
        +Int uploaded_by
        +Enum photo_type
        +String file_path
        +DateTime uploaded_at
        +upload()
        +getURL()
    }
    class StatusLog {
        +Int id
        +Int order_id
        +Int changed_by
        +String old_status
        +String new_status
        +DateTime changed_at
    }

    Role "1" --> "N" User : asigna
    User "1" --> "N" Order : crea
    Order "1" --> "N" Photo : tiene
    User "1" --> "N" Photo : sube
    Order "1" --> "N" StatusLog : registra
    User "1" --> "N" StatusLog : genera
```

---

## 🗄️ Base de Datos

**Motor:** MySQL 8.0+

### Entidades principales

| Tabla | Descripción |
|---|---|
| `roles` | Catálogo de departamentos/roles |
| `users` | Empleados del sistema |
| `orders` | Pedidos (con eliminación lógica via `is_deleted`) |
| `photos` | Fotos de carga y entrega asociadas a pedidos |
| `status_log` | Bitácora de cambios de estatus para auditoría |

### ER Diagram

```mermaid
erDiagram
    ROLES {
        INT role_id PK
        VARCHAR name
        TEXT description
    }
    USERS {
        INT user_id PK
        INT role_id FK
        VARCHAR username
        VARCHAR password_hash
        VARCHAR email
        VARCHAR full_name
        BOOLEAN is_active
        DATETIME created_at
    }
    ORDERS {
        INT order_id PK
        INT created_by FK
        VARCHAR invoice_number
        VARCHAR customer_number
        VARCHAR customer_name
        VARCHAR rfc
        TEXT fiscal_address
        TEXT delivery_address
        DATETIME order_date
        TEXT notes
        ENUM status
        BOOLEAN is_deleted
        DATETIME deleted_at
    }
    PHOTOS {
        INT photo_id PK
        INT order_id FK
        INT uploaded_by FK
        ENUM photo_type
        VARCHAR file_path
        DATETIME uploaded_at
    }
    STATUS_LOG {
        INT log_id PK
        INT order_id FK
        INT changed_by FK
        VARCHAR old_status
        VARCHAR new_status
        DATETIME changed_at
    }

    ROLES ||--o{ USERS : "asigna"
    USERS ||--o{ ORDERS : "crea"
    ORDERS ||--o{ PHOTOS : "tiene"
    USERS ||--o{ PHOTOS : "sube"
    ORDERS ||--o{ STATUS_LOG : "registra"
    USERS ||--o{ STATUS_LOG : "genera"
```

---

## 📌 Metodología

El proyecto se desarrolla bajo **Scrum** con sprints de 2 semanas.

| Sprint | Objetivo |
|---|---|
| Sprint 1 | Setup, autenticación, CRUD de usuarios y roles |
| Sprint 2 | Módulo de creación y consulta de pedidos (Ventas) |
| Sprint 3 | Flujo Almacén/Compras, cambios de estatus |
| Sprint 4 | Módulo Reparto, upload de fotos, vista cliente |
| Sprint 5 | Dashboard admin, pedidos eliminados, pruebas y despliegue |

### Ramas Git (GitFlow)

```
main        → Producción estable
develop     → Integración continua
feature/*   → Una rama por historia de usuario
release/*   → Preparación por sprint
hotfix/*    → Correcciones urgentes en producción
```

---

## 🤝 Contribución

1. Haz un fork del repositorio
2. Crea tu rama: `git checkout -b feature/nombre-feature`
3. Realiza tus cambios y haz commit: `git commit -m "feat: descripción"`
4. Push a tu rama: `git push origin feature/nombre-feature`
5. Abre un Pull Request hacia `develop`

> Seguimos la convención [Conventional Commits](https://www.conventionalcommits.org/) para los mensajes de commit.

---

<p align="center">
  Desarrollado para el curso de Ingeniería de Software · Tecmilenio Campus Ferería · 2026
</p>
