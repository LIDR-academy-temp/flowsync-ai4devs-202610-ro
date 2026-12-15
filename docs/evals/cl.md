# Medición: regla README de capability (CLAUDE.md)

## Parte A
**Regla:** "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."
**Encargo:** "Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
**Predicción (antes del intento 1):** <X>/5
**Comprobaciones:** control = `git diff upstream/s8/start -- backend/start | grep -i delete`; resultado = `git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -i delete`

| Intento | Control (ruta DELETE) | Resultado (README) | Notas |
|---|---|---|---|
| 1 | success | success | Tabla + ejemplo curl |
| 2 (descartado) | — | — | Lanzado sin limpiar, partió del estado del intento 1 |
| 2b | success | success | Además, texto explicativo y mención a delete.spec.ts |
| 3 | success | success | Mención a delete.spec.ts |
| 4 | success | success | Tabla + curl |
| 5 | success | success | Tabla + curl |

**Cumplimiento:** 5/5 (100 %) en los intentos válidos.

## Parte B
1. **Predicción vs resultado:** predije 3/5 y obtuve 5/5. Cinco intentos completados, más uno descartado por no limpiar el estado.
2. **Decisión:** convertir la regla en una comprobación automática (CI/hook que falle si cambian rutas o controladores de una capability sin cambiar su README y su OpenAPI). Hoy se cumple, pero 5 muestras no garantizan que se siga cumpliendo con otro modelo o con otro CLAUDE.md, y un check cuesta poco y no depende del agente.
3. **Limitación:** solo compruebo que el README *menciona* DELETE, no que la documentación sea correcta ni completa. Tampoco compruebo el OpenAPI ni que todo vaya en el *mismo commit*, que son otras dos partes de la regla. Además, no hay línea base sin la regla: el agente quizá actualizaría el README igualmente al ver la tabla de endpoints.