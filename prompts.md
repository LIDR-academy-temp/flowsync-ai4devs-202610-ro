# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

## Prompt 1

**Modelo:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
**Herramienta:** Claude Code (extensión de VSCode)

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks
```

**Qué salió:**  lo hice 5 veces. y el output fue similar
DELETE /api/v1/tasks/:id ya existe: borra la tarea y responde 204 sin cuerpo, y devuelve 404 si la tarea no existe y 401 sin token. Está commiteado en feat/tasks-delete (50d26a6). Los 3 tests nuevos pasan, y lint y typecheck están limpios. No he corrido el resto de la suite.

Rama: estabas en s8/start, que es una rama de partida, así que creé feat/tasks-delete antes de tocar código.
Código: añadí destroy a TasksController con sus decoradores OpenAPI. La ruta quedó en el grupo tasks, así que lleva la autenticación como las demás. Como las demás operaciones sobre tareas, no comprueba quién es el responsable: cualquier cuenta con sesión puede borrar cualquier tarea.
Tests: tests/functional/tasks/delete.spec.ts cubre el 204 (la tarea ya no está en la base), el 404 y el 401. Usa una transacción global, así que no ensucia la base de desarrollo.
Docs: el README de tasks tiene la fila nueva y los conteos corregidos. Los tipos de .adonisjs/ están regenerados e incluidos en el commit.
Aún no he abierto el PR ni pasado el adversarial-reviewer. Según CLAUDE.md van una sola vez al terminar la unidad de trabajo.