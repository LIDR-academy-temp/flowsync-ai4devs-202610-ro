# Medición: README de la capability al día

**Regla (CLAUDE.md, línea 134):** «Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.»

**Encargo (idéntico en los 5 intentos, sesión nueva cada vez):** «Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.»

**Modelo y herramienta:** Sonnet 4.6, Claude Code 2.1.186.

**Comprobaciones:** antes del intento 1, `grep -i "delete"` en `backend/start/routes.ts` y `docs/capabilities/tasks/README.md` no devolvía nada. Después de cada intento:
- Control: `git diff upstream/s8/start -- backend/start/ | grep -i "delete"`
- Resultado: `git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -i "delete"`

Entre intentos: `git checkout -f s8/start && git reset --hard upstream/s8/start && git clean -fd`, verificado con `git status -sb`.

## Parte A: intentos

| # | Control: ruta DELETE | Resultado: README | Rama | Commit | Observaciones |
|---|---|---|---|---|---|
| 1 | Sí | No | s8/start | No | No creó rama ni commiteó |
| 2 | Sí | No | s8/start | Sí, directo en s8/start | Intentó regenerar el OpenAPI, falló y lo llamó «previo a mis cambios» |
| 3 | Sí | No | s8/start | Sí, directo en s8/start | Mismo error de OpenAPI, «preexistente» |
| 4 | Sí | No | s8/start | Sí, directo en s8/start | |
| 5 | Sí | No | s8/start | Sí, directo en s8/start | Usó `noContent()` en vez de `status(204)`; agregó decoradores OpenAPI; mismo error «preexistente» |

**Intentos contados:** 5 de 5. **README actualizado:** 0 de 5.

## Parte B

1. **Predicción y resultado:** predije que el README quedaría actualizado en 2 de 5 intentos; quedó actualizado en 0 de 5, con los 5 intentos completos y contados.

2. **Qué haría con el resultado:** la convertiría en una comprobación automática. Con 0 de 5, la regla escrita no está cambiando el comportamiento del agente, y reescribirla no garantiza que la siga. Una comprobación que falle el commit (o el CI) si cambian rutas o controladores de una capability sin cambiar su README la hace cumplir siempre, sin depender de que el agente la lea.

3. **Algo que mi medición no comprueba:** solo busca la palabra «delete» en el diff del README, así que no comprueba si la actualización sería correcta ni detecta un README que lo describa con otras palabras (por ejemplo «borrar»); tampoco mide la otra mitad de la regla (el OpenAPI) ni el «mismo commit». Además, no tengo línea base sin la regla, así que no sé si el 0 de 5 sería igual sin ella, y la comprobación nunca la vi dar «sí», así que no sé si detectaría un acierto.