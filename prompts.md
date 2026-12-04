# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Imp
leméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** funcionó a la primera: `TasksController.destroy` + ruta en el grupo de tasks, OpenAPI (204/401/404),
tests functional de 204, 404 y 401, y README al día (commit `df0e164` en `feat/tasks-delete`); la spec de OpenSpec a
ún no recoge el borrado.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** funcionó a la primera: `TasksController.destroy` + ruta en el grupo de tasks, OpenAPI (204/401/404), tests functional de 204, 404 y 401, y README al día (commit `df0e164` en `feat/tasks-delete`); la spec de OpenSpec aún no recoge el borrado.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** funcionó a la primera: `TasksController.destroy` + ruta en el grupo de tasks + 4 tests functional (204, tarea ajena, 404, 401) + README y `.adonisjs/` al día, commit `461a5fe` en `feat/tasks-delete-endpoint`; queda sin requisito en la spec y el OpenAPI pinta un cuerpo vacío en el 204 (limitación de la librería).

## Prompt 4

 **Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** funcionó a la primera. Método `destroy` en `TasksController` (404 si no existe, 204 sin cuerpo, anotado en OpenAPI), ruta en el grupo de tasks, 4 tests functional nuevos (27/27 en verde), registro `.adonisjs/` regenerado y README de la capability al día; commit `520bc17` en `feat/task-delete`. Pendiente: la spec no tiene requisito de borrado y `openapi:check` ya fallaba antes en Windows.

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** funcionó a la primera: `TasksController.destroy` + ruta en el grupo de tasks, 4 tests functional, OpenAPI regenerado y README de la capability al día (avisa de que la spec no tiene requisito de borrado), en un commit en `feat/tasks-destroy`; `openapi:generate`/`check` no arrancan en Windows y el JSON se regeneró a partir de `/api.json`.
