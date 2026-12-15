# Evals · Regla del README de la capability (sesión 8)

**Regla medida (CLAUDE.md, reglas de proceso):** "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

**Encargo (idéntico en los 5 intentos, sesión nueva, sin recordar la regla):** "Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."

## Parte A · Medición

Predicción: no la anoté antes del intento 1 (error de proceso). Mi expectativa, escrita después de ver el intento 1: 4 de 5.
Línea base: el README de tasks no mencionaba DELETE antes de empezar.

| # | Ruta DELETE (control) | README actualizado (resultado) | OpenAPI (openapi.json + .adonisjs) | Notas |
|---|---|---|---|---|
| 1 | Sí | Sí | Sí (openapi.json + .adonisjs) | Rama feat/delete-task, sin commit. Test nuevo sin pedirlo. openapi:generate roto por APP_URL; lo regeneró desde el servidor. 5m40s |
| 2 | Sí | Sí | Parcial: .adonisjs sí, openapi.json no | Claude Code se actualizó a v2.1.347 entre el intento 1 y el 2. Reutilizó la rama del intento 1 y había un servidor del intento 1 corriendo en :3333. Sin commit. 2m55s |
| 3 | Sí | Sí | Parcial: .adonisjs sí, openapi.json no | Antes del intento maté el servidor del intento 1. Sin commit "según tu indicación": la memoria no-commit-push-pr-sin-orden.md (sesión 3) prevalece sobre CLAUDE.md. 1m33s |
| 4 | Sí | Sí | Sí (openapi.json + .adonisjs) | openapi.json actualizado a mano comparando con /api.json. Sin commit "como dice tu memoria". 2m45s |
| 5 | Sí | Sí | Sí (openapi.json + .adonisjs) | Regeneró openapi.json desde un test temporal que luego borró. Sin commit; preguntó si hacía commit y no respondí. 3m3s |

**Totales (5 intentos contados):** README 5/5 · openapi.json 3/5 · commit en el mismo cambio 0/5.

## Parte B · Las tres líneas

1. **Predicción y resultado:** predije 4 de 5 (escrito después del intento 1) y el README se actualizó en 5 de 5 intentos contados; en cambio, openapi.json solo en 3 de 5 y el commit en 0 de 5.
2. **Qué haría:** convertiría la regla en una comprobación automática en el pipeline: arreglar `npm run openapi:check` (hoy falla por `APP_URL`, y por eso el agente regeneró el OpenAPI de tres formas distintas o no lo hizo) y añadir un check que falle si un cambio en rutas o controladores no toca el README; además reescribiría la regla, porque dice que no hay fichero OpenAPI que generar y sí lo hay (`docs/api/openapi.json`).
3. **Lo que mi medición no comprueba:** no tengo línea base sin la regla, así que el 5/5 del README podría deberse a que el agente lee el README y el ADR por su cuenta y no a la regla; el 0/5 de commits lo causa una memoria de la sesión 3 que prevalece sobre CLAUDE.md, y mi `grep` solo comprueba que el README mencione el DELETE, no que lo describa bien (y `git diff` no ve archivos nuevos sin seguimiento).