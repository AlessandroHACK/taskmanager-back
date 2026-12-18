# TaskManager — Backend

API REST de **TaskManager**, una aplicación para gestionar proyectos, tareas y equipos de trabajo. Este repositorio contiene el backend (parte del stack MERN); el frontend está hecho con React.

## Funcionalidades

- **Cuentas de usuario:** registro, confirmación de cuenta por email con un código de 6 dígitos e inicio de sesión.
- **Recuperación de contraseña:** envío de código por email, validación y restablecimiento.
- **Perfil:** consultar y actualizar datos del usuario, cambiar y verificar contraseña.
- **Proyectos:** crear, listar, consultar, editar y eliminar. El creador es el *manager*; los miembros del equipo también pueden verlos.
- **Tareas:** crear, consultar, editar y eliminar tareas dentro de un proyecto, y cambiar su estado (`pending`, `onHold`, `inProgress`, `underReview`, `completed`) guardando quién hizo cada cambio.
- **Equipo:** buscar usuarios por email, agregarlos o quitarlos de un proyecto.
- **Notas:** agregar, listar y eliminar notas en cada tarea (solo su autor puede eliminarlas).

## Tecnologías

- **Node.js + TypeScript** con **Express 4**
- **MongoDB** con **Mongoose**
- **JWT** (header `Authorization: Bearer`) para la autenticación y **bcrypt** para las contraseñas
- **express-validator** para validar peticiones
- **Nodemailer** para los emails
- **CORS**, **Morgan** y **dotenv**

## Requisitos

- Node.js 18 o superior
- Una base de datos MongoDB (local o MongoDB Atlas)
- Un servidor SMTP para el envío de emails (por ejemplo Mailtrap en desarrollo)

## Instalación

```bash
npm install
```

Crea un archivo `.env` en la raíz del proyecto:

```env
# Conexión a MongoDB
DATABASE_URL=mongodb://localhost:27017/<base_de_datos>

# URL del frontend (CORS y enlaces de los emails)
FRONTEND_URL=http://localhost:5173

# Servidor SMTP para enviar emails
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=

# Seguridad
JWT_SECRET=

# Opcional, por defecto 4000
PORT=4000
```

## Uso

Inicia el servidor en modo desarrollo:

```bash
npm run dev
```

La API queda en `http://localhost:4000`.

## Scripts

| Script | Descripción |
| --- | --- |
| `npm run dev` | Servidor en desarrollo con recarga automática (nodemon + ts-node) |
| `npm run dev:api` | Igual que `dev`, pero permite peticiones sin `Origin` (Postman, Thunder Client, etc.) |

> ℹ️ CORS solo acepta peticiones desde `FRONTEND_URL`. Para probar la API con herramientas como Postman usa `npm run dev:api`.

## Autenticación

Las rutas de `/api/projects` y las marcadas con ✅ de `/api/auth` requieren el header:

```
Authorization: Bearer <token>
```

El token JWT (válido por 180 días) se devuelve al iniciar sesión. Los códigos de confirmación y restablecimiento son de 6 dígitos y expiran a los 10 minutos.

## Endpoints

### Auth — `/api/auth`

| Método | Ruta | Descripción | Sesión |
| --- | --- | --- | :---: |
| POST | `/create-account` | Registrar usuario y enviar código por email | |
| POST | `/confirm-account` | Confirmar cuenta con el código recibido | |
| POST | `/login` | Iniciar sesión (devuelve el JWT) | |
| POST | `/request-code` | Solicitar un nuevo código de confirmación | |
| POST | `/forgot-password` | Solicitar código para restablecer contraseña | |
| POST | `/validate-token` | Validar el código de restablecimiento | |
| POST | `/update-password/:token` | Definir nueva contraseña con el código | |
| GET | `/user` | Obtener el usuario autenticado | ✅ |
| PUT | `/profile` | Actualizar nombre y email | ✅ |
| POST | `/update-password` | Cambiar contraseña | ✅ |
| POST | `/check-password` | Verificar la contraseña actual | ✅ |

### Proyectos — `/api/projects`

Todas requieren sesión. 🔒 indica que solo el manager del proyecto puede ejecutarla.

| Método | Ruta | Descripción | Solo manager |
| --- | --- | --- | :---: |
| POST | `/` | Crear proyecto | |
| GET | `/` | Listar proyectos donde el usuario es manager o miembro | |
| GET | `/:id` | Obtener un proyecto con sus tareas | |
| PUT | `/:projectId` | Actualizar proyecto | 🔒 |
| DELETE | `/:projectId` | Eliminar proyecto, sus tareas y notas | 🔒 |

### Tareas — `/api/projects/:projectId/tasks`

| Método | Ruta | Descripción | Solo manager |
| --- | --- | --- | :---: |
| POST | `/` | Crear tarea | 🔒 |
| GET | `/` | Listar tareas del proyecto | |
| GET | `/:taskId` | Obtener una tarea | |
| PUT | `/:taskId` | Actualizar tarea | 🔒 |
| DELETE | `/:taskId` | Eliminar tarea y sus notas | 🔒 |
| POST | `/:taskId/status` | Cambiar el estado de la tarea | |

### Equipo — `/api/projects/:projectId/team`

| Método | Ruta | Descripción | Solo manager |
| --- | --- | --- | :---: |
| POST | `/find` | Buscar un usuario por email | |
| POST | `/` | Agregar miembro (`id` en el body) | 🔒 |
| GET | `/` | Listar miembros del equipo | |
| DELETE | `/:userId` | Quitar miembro | 🔒 |

### Notas — `/api/projects/:projectId/tasks/:taskId/notes`

| Método | Ruta | Descripción |
| --- | --- | --- |
| POST | `/` | Crear nota |
| GET | `/` | Listar notas de la tarea |
| DELETE | `/:noteId` | Eliminar nota (solo su autor) |

## Modelo de datos

- **User:** `name`, `email`, `password`, `confirmed`
- **Token:** `token`, `user`. Código temporal que expira a los 10 minutos.
- **Project:** `projectName`, `clientName`, `description`, `manager`, `team`, `tasks`
- **Task:** `name`, `description`, `project`, `status`, `completedBy`, `notes`
- **Note:** `content`, `createdBy`, `task`

Al eliminar un proyecto se eliminan sus tareas y notas; al eliminar una tarea se eliminan sus notas.

## Estructura

```
src/
├── config/        # CORS, conexión a MongoDB y nodemailer
├── controllers/   # Lógica de auth, proyectos, tareas, equipo y notas
├── emails/        # Plantillas de emails
├── middleware/    # Autenticación, validaciones y comprobación de recursos
├── models/        # Modelos de Mongoose
├── routes/        # Definición de rutas
├── utils/         # JWT, hash de contraseñas y generación de códigos
├── server.ts      # Configuración de Express
└── index.ts       # Punto de entrada
```
