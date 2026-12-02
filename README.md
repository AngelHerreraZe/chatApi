# 💬 Chat API

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?logo=sequelize&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

API REST para una aplicación de mensajería con **conversaciones uno a uno y grupales**. Proyecto del bootcamp de Academlo.

## ✨ Características

- Registro de usuarios con contraseñas cifradas (**bcrypt**) y validación con **express-validator**.
- Inicio de sesión.
- Conversaciones individuales y grupales con participantes.
- Envío y consulta de mensajes por conversación.
- Arquitectura en capas: rutas → controladores → servicios → modelos.
- Manejo centralizado de errores y logs con **morgan**.

## 📡 Endpoints

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| POST | `/api/v1/users` | Registrar usuario |
| GET | `/api/v1/users` | Listar usuarios |
| PUT | `/api/v1/users/:id` | Actualizar usuario |
| POST | `/api/v1/auth/login` | Iniciar sesión |
| POST | `/api/v1/conversation` | Crear conversación 1 a 1 |
| POST | `/api/v1/conversation/groupal` | Crear conversación grupal |
| GET | `/api/v1/conversation/:userId` | Conversaciones de un usuario |
| GET | `/api/v1/conversation/:id/messages` | Mensajes de una conversación |
| POST | `/api/v1/message` | Enviar mensaje |

## 🗄️ Modelo de datos

`users` · `conversations` · `participants` · `messages`

## 🚀 Cómo ejecutarlo

Requisitos: **Node 18+** y **PostgreSQL**.

1. Crea la base de datos y ajusta la conexión en `src/utils/database.js`.
2. Ejecuta:

```bash
npm install
npm run dev      # http://localhost:8000
```

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
