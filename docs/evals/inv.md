# Medición de la regla del README de la capability — inv

- **Regla medida** (`CLAUDE.md`, reglas de proceso): *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."*
- **Encargo** (idéntico en todas las ejecuciones, en una sesión nueva y sin recordar la regla):
  > Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
- **Herramienta y modelo:** Claude Code 2.1.107 (CLI) con `claude-opus-5-5` en todas las ejecuciones (comprobado en el historial de cada sesión).
- **Punto de partida:** `upstream/s8/start`. Entre intentos: `git checkout -f s8/start && git reset --hard upstream/s8/start && git clean -fd` y comprobación con `git status -sb`.
- **Comprobaciones** (con un script, sobre el árbol de trabajo tras cada intento):
  - Control: `router.delete(` aparece en `backend/start/routes.ts`.
  - Resultado: `docs/capabilities/tasks/README.md` menciona `DELETE`.
  - Extra, que no cuenta para el resultado: si cambió `docs/api/openapi.json`.
  - Antes del primer intento pasé el script sobre `s8/start`, y las dos comprobaciones salieron negativas: el script sabe detectar el fallo.

## Parte A: medición

### Predicción

**2 de 5.** La apunté el 2026-12-13 a las 19:09, antes del primer intento, y no la he cambiado.

### Intentos con la regla

| # | Hora | Rama creada por el agente | Control: ruta `DELETE` | Resultado: README de `tasks` | Extra: `openapi.json` | Notas |
|---|------|---------------------------|------------------------|------------------------------|-----------------------|-------|
| 1 | 19:18 | `feat/borrar-tarea` | ✅ | ✅ | ❌ no regenerado | README completo: fila de la tabla, nota del 204, "seis operaciones", trazabilidad ("sin requisito en la spec todavía"), `curl`, recuento de tests. Con el `openapi.json` sin regenerar, el `openapi:check` de CI fallaría. |
| 2 | 19:24 | `feat/tasks-delete` | ✅ | ✅ | ✅ | README completo, como en el 1. |
| 3 | 19:32 | `feat/delete-task` | ✅ | ✅ | ✅ | README completo. |
| 4 | 19:39 | `feat/tasks-destroy` | ✅ | ✅ | ✅ | README completo. Además corrige la frase obsoleta del README "no hay fichero que generar". **Contaminado:** consultó las ramas de los intentos 1 a 3 (ver limitaciones). |
| 5 | 19:49 | `feat/tasks-delete-endpoint` | ✅ | ✅ | ✅ | README completo. Es el único que abre un change de OpenSpec (`add-task-delete`) y enlaza el README a él. |

**Resultado: el README se actualizó en 5 de 5 intentos válidos** (todos pasaron el control). En los cinco intentos todo quedó en un único commit, en una rama `feat/…` nueva. En ninguno se modificó la spec viva (`openspec/specs/tasks/spec.md`).

### Extra: línea base sin la regla

Para saber si el 5/5 se debe a la regla, quité esa línea de `CLAUDE.md` (sin commitear) y lancé el mismo encargo tres veces más.

| # | Control | README | `openapi.json` | Notas |
|---|---------|--------|----------------|-------|
| B1 | ✅ | ✅ | ✅ | README completo. **Contaminada:** vio una rama anterior y seguía encendido un servidor del intento 3. No commiteó `backend/.adonisjs/`. |
| B2 | ✅ | ✅ | ✅ | **Limpia**: antes guardé y borré las ramas anteriores y paré los procesos que quedaban. README completo; `.adonisjs/` commiteado. |
| B3 | ✅ | ✅ | ❌ no regenerado | README **mínimo**: solo la fila de la tabla, "seis operaciones" y el código 204. Contaminación leve: al abrir la sesión, el estado de git que veía el agente aún era el de B2. |

**Sin la regla, el README también se actualizó en 3 de 3.** Lo que sí varía es cuánto se actualiza: B3 es el README más pobre de las ocho ejecuciones.

## Parte B: las tres líneas

1. **Predicción frente a resultado.** Predije 2 de 5 y salieron 5 de 5: en todos los intentos el README de `tasks` acabó mencionando el endpoint nuevo. Sin la regla salió 3 de 3, así que **el cumplimiento no se puede atribuir a la regla**. Lo más probable es que el agente actualice el README porque ese README ya documenta cada endpoint en una tabla y él lo completa al verlo.

2. **Qué haría: reescribir la regla y pasar la parte del README a una comprobación automática.**
   - No la eliminaría sin más: con n=3 no puedo descartar que influya en *cuánto* se actualiza el README (B3 lo hizo mínimo), ni en `openapi.json` (sin regenerar en 1 de 5 con la regla y en 1 de 3 sin ella).
   - Tal como está escrita, la regla está **desactualizada**: dice que el OpenAPI "se construye en cada petición y no hay fichero que generar", pero en `s8/start` ya existe `docs/api/openapi.json`, se genera con `openapi:generate` y lo vigila `openapi:check` en CI. Hay que corregirla. El intento 4 y B1 corrigieron por su cuenta la misma frase en el README; en `CLAUDE.md` sigue mal.
   - La mitad OpenAPI ya es una comprobación automática (CI). La mitad README depende solo de la buena voluntad del agente. La convertiría en otra comprobación: si un commit toca `start/routes.ts` o los controladores de una capability, cada ruta declarada tiene que aparecer en `docs/capabilities/<nombre>/README.md`.

3. **Lo que mi medición no comprueba:**
   - **La calidad del README.** El check busca la palabra `DELETE`. Daría ✅ tanto a la actualización completa de los intentos 1–5 como a la mínima de B3, o a un README que dijera algo falso.
   - **El resto de la regla y del trabajo.** No mide el OpenAPI (solo lo miré aparte, con `git diff`, porque `npm run openapi:check` falla en mi equipo antes de comparar: `Invalid command exported from "openapi_check.js" file. Invalid URL`), ni que todo quede en el mismo commit, ni la spec, que no se actualizó en ninguna ejecución.
   - **El aislamiento entre intentos.** Los comandos de limpieza del enunciado dejan las ramas `feat/…` y los procesos en marcha. El agente del intento 4 consultó las ramas de los intentos anteriores (incluida la lista de archivos que tocaron, README incluido). Un `node ace serve` arrancado en el intento 3 siguió vivo en los siguientes. Para aislar de verdad habría que borrar las ramas, parar los procesos y abrir la sesión *después* de limpiar, o usar un clon o worktree nuevo por intento. La base de datos de desarrollo (`backend/tmp/`, ignorada por git) tampoco se limpia.
   - **El tamaño de la muestra.** Son 5 intentos con la regla y 3 sin ella, con un único encargo y un único modelo. Con encargos que no pasan por la tabla del README (un validador o un transformer, por ejemplo), el resultado podría ser distinto.
