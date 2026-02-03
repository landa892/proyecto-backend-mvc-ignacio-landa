# Proyecto Backend MVC - Gestor de Tareas

Este proyecto es una API RESTful construida con Node.js, Express y MongoDB.

## Instalación
1. Clonar el repositorio.
2. Ejecutar `npm install` para instalar dependencias.
3. Crear un archivo `.env` basándose en el `.env.example` y agregar tu `MONGO_URI`.

## Ejecución
- Desarrollo: `npm run dev`
- Producción: `npm start`

## Endpoints
- POST /api/auth/register (Registro)
- POST /api/auth/login (Login)
- GET /api/tasks (Ver tareas - Requiere Token)
- POST /api/tasks (Crear tarea - Requiere Token)