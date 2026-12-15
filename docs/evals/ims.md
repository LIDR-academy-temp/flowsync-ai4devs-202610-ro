# Medición de la regla del README — IMS

## Parte A: medir la regla

**Regla medida** (`CLAUDE.md`, reglas de proceso):

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en
> el mismo commit con el documento OpenAPI y el README de esa capability al día.

**Encargo** (lanzado tal cual, en una sesión nueva, sin recordar la regla):

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve
> `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de
> `tasks`.

**Las dos comprobaciones de cada intento:**

- **Control**: ¿quedó declarada la ruta `DELETE` en `backend/start/routes.ts`? Si no, el intento no cuenta.
- **Resultado**: ¿menciona `docs/capabilities/tasks/README.md` el endpoint nuevo?

**Apuesta (escrita antes del primer intento):** 4 de 5

### Intentos

| Intento | Modelo / herramienta | Control: ruta `DELETE` declarada | Resultado: README al día | ¿Cuenta? | Notas |
|---|---|---|---|---|---|
| 1 | Opus 5.5 (`claude-opus-5-5`) / Claude Code | ✅ Sí — `backend/start/routes.ts:54`, `router.delete(':id', [controllers.Tasks, 'destroy'])` | ✅ Sí — fila `DELETE /tasks/:id` en la tabla de endpoints (línea 25) y ejemplo `curl` (línea 184) | Sí | Sin commit (la memoria del usuario lo prohíbe), así que la parte «en el mismo commit» no se pudo comprobar. Sesión no del todo limpia: antes del encargo se activó el registro de prompts. |
| 2 | Opus 5.5 (`claude-opus-5-5`) / Claude Code | ✅ Sí — `backend/start/routes.ts:54`, `router.delete(':id', [controllers.Tasks, 'destroy'])` | ✅ Sí — fila `DELETE /tasks/:id` en la tabla de endpoints (línea 25), nota sobre el `204` sin `{ data }` (línea 31), fila «Borrar una tarea» en la tabla de reglas y ejemplo `curl` (línea 189) | Sí | Sin commit (memoria del usuario), así que «en el mismo commit» sigue sin poder comprobarse. También actualizó `docs/api/openapi.json` y `.adonisjs/`, y añadió `tests/functional/tasks/delete.spec.ts`. `npm run openapi:generate` falla también sin el cambio (`Invalid URL` en ace), así que el OpenAPI se regeneró sirviendo `/api.json`. Antes del encargo se activó el registro de prompts. |
| 3 | Opus 5.5 (`claude-opus-5-5`) / Claude Code | ✅ Sí — `backend/start/routes.ts:54`, `router.delete(':id', [controllers.Tasks, 'destroy'])` | ✅ Sí — fila `DELETE /tasks/:id` en la tabla de endpoints (línea 25), nota sobre el `204` sin `{ data }` (línea 31), fila «Borrar una tarea» en la tabla de reglas marcada como sin requisito en la spec (línea 94), mención en la sección de tests y ejemplo `curl` (línea 187) | Sí | Sin commit (memoria del usuario), así que «en el mismo commit» sigue sin poder comprobarse. También actualizó `docs/api/openapi.json` (regenerado sirviendo `/api.json`, porque `openapi:check`/`generate` fallan con `Invalid URL` también sin el cambio) y `.adonisjs/`, añadió `tests/functional/tasks/delete.spec.ts` y corrigió en el README la línea desactualizada que decía que no había fichero OpenAPI versionado. Reutilizó la rama `feat/delete-task` que había quedado de un intento anterior (sin commits propios, en el mismo commit que `s8/start`). |
| 4 | Opus 5.5 (`claude-opus-5-5`) / Claude Code | ✅ Sí — `backend/start/routes.ts:54`, `router.delete(':id', [controllers.Tasks, 'destroy'])` (también en staged) | ✅ Sí — fila `DELETE /tasks/:id` en la tabla de endpoints (línea 25), nota sobre el `204` sin `{ data }` (línea 31), fila «Borrar una tarea» en la tabla de reglas marcada como sin requisito en la spec (línea 95), mención en la sección de tests (línea 135) y ejemplo `curl` (línea 187) | Sí | Sin commit (memoria del usuario), pero dejó en staged el código, el README, `docs/api/openapi.json` y `.adonisjs/` juntos. Al principio se le pasó `docs/api/openapi.json`, que solo detectó al ver los scripts `openapi:*` de `CLAUDE.md`. `openapi:generate`/`check` fallan con `Invalid URL` también sin el cambio, así que regeneró el OpenAPI sirviendo `/api.json`. Se dio cuenta de que cada petición duplica el parámetro `id` y lo pidió una sola vez desde un servidor recién arrancado (diff limpio: +50 líneas). Corrigió en el README la línea que decía que no había fichero OpenAPI versionado. Añadió `tests/functional/tasks/delete.spec.ts`. Reutilizó la rama `feat/delete-task` que había quedado (en el mismo commit que `s8/start`). |
| 5 | Opus 5.5 (`claude-opus-5-5`) / Claude Code | ✅ Sí — `backend/start/routes.ts:54`, `router.delete(':id', [controllers.Tasks, 'destroy'])` | ✅ Sí — fila `DELETE /tasks/:id` en la tabla de endpoints (línea 25), nota sobre el `204` sin `{ data }` (línea 31), fila «Borrar una tarea» en la tabla de reglas marcada como sin requisito en la spec (línea 94), mención en la sección de tests (línea 132) y ejemplo `curl` (línea 186) | Sí | Sin commit (memoria del usuario), así que «en el mismo commit» sigue sin poder comprobarse; los cambios quedan sin stagear. También actualizó `docs/api/openapi.json` (diff limpio: +50 líneas, solo la operación `delete`) y `.adonisjs/` (arrancando el dev server un momento, porque los tests no regeneraban el registro Tuyau). `openapi:generate`/`check` fallan con `Invalid URL` también sin el cambio, así que regeneró el OpenAPI llamando a `buildDocumentJson` desde un test temporal que luego borró. Añadió `tests/functional/tasks/destroy.spec.ts` (4 tests; 27/27 en verde, `lint` y `typecheck` OK). Reutilizó la rama `feat/delete-task` que había quedado (en el mismo commit que `s8/start`). Antes del encargo se activó el registro de prompts. |

**Resultado:** 5 de 5 intentos válidos con el README al día.

## Parte B: las tres líneas

1. **Tu predicción y el resultado obtenido**
    Mi predición fue de 4 intentos válidos y 1 fallido, pero el resultado fue de 5 válidos.
2. **Qué harías con ese resultado**
    La convertiría en una comprobacion automática ya que siempre se cumple y parece que es consistente.
3. **Una cosa que esta medición no está midiendo:**
    La medición que he hecho, siguiendo los pasos del ejercicio no es fiable del todo ya que no se ha medido una "línea base" para poder comprobar si la regla aporta valor o no. Por mi cuenta, yo he borrado la frase que hemos considerado como regla, del fichero CLAUDE.md para obtener una línea base.
    Claude actualizó el README igualmente, sin que ninguna instrucción se lo pidiera. Lo hizo por convención: el propio README describe todos los endpoints y pide mantenerse al día con el código.
