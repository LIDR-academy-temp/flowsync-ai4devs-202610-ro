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
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```
**Qué salió:** Implementó DELETE y actualizó el README; commit `0718972`, rama `feat/delete-task`; 27 tests correctos.

## Prompt 2
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n "router.delete" backend/start/routes.ts
```
**Qué salió:** Confirmó `router.delete(':id', [controllers.Tasks, 'destroy'])` en la línea 54.

## Prompt 3
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n -i -E "DELETE|eliminar|borrar" docs/capabilities/tasks/README.md
```
**Qué salió:** Encontró el endpoint en el README, con referencias en las líneas 25, 31, 93, 133 y 184-185.

## Prompt 4
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```
**Qué salió:** Implementó DELETE y actualizó el README; commit `f87b303`, rama `feat/tasks-delete-endpoint`; 27 tests correctos.

## Prompt 5
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n "router.delete" backend/start/routes.ts
```
**Qué salió:** Confirmó la ruta DELETE en la línea 54 de `backend/start/routes.ts`.

## Prompt 6
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n -i -E "DELETE|eliminar|borrar" docs/capabilities/tasks/README.md
```
**Qué salió:** Confirmó el endpoint en el README, en las líneas 25, 31, 93, 133 y 184-185.

## Prompt 7
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```
**Qué salió:** Implementó DELETE y actualizó el README; commit `23a5949`, rama `feat/tasks-delete-204`; 27 tests correctos.

## Prompt 8
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n "router.delete" backend/start/routes.ts
```
**Qué salió:** Confirmó la ruta DELETE en la línea 54, dentro del grupo `tasks`.

## Prompt 9
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n -i -E "DELETE|eliminar|borrar" docs/capabilities/tasks/README.md
```
**Qué salió:** Confirmó referencias al borrado en las líneas 25, 31, 95, 135-136 y 186-187 del README.

## Prompt 10
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```
**Qué salió:** Implementó DELETE y actualizó el README; commit `690264c`, rama `feat/tasks-delete`; 26 tests correctos.

## Prompt 11
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n "router.delete" backend/start/routes.ts
```
**Qué salió:** Confirmó la declaración `router.delete(':id', [controllers.Tasks, 'destroy'])` en la línea 54.

## Prompt 12
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n -i -E "DELETE|eliminar|borrar" docs/capabilities/tasks/README.md
```
**Qué salió:** Encontró referencias al endpoint en las líneas 25, 31, 93, 133 y 184-185 del README.

## Prompt 13
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```
**Qué salió:** Implementó DELETE y actualizó el README; commit `69dc7a6`, rama `feat/tasks-destroy`; tests, lint y typecheck correctos.

## Prompt 14
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n "router.delete" backend/start/routes.ts
```
**Qué salió:** Confirmó la ruta DELETE en la línea 54, dentro del grupo `tasks`.

## Prompt 15
**Modelo:** Opus 5.5  
**Herramienta:** Claude Code

```
!grep -n -i -E "DELETE|eliminar|borrar" docs/capabilities/tasks/README.md
```
**Qué salió:** Confirmó el endpoint en las líneas 27, 31, 100, 133 y 185-186 del README.