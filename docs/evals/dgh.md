# Medición: ¿se cumple la regla del README?

## Parte A: la medición

**La regla** (`CLAUDE.md`, «Reglas de proceso»):

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en
> el mismo commit con el documento OpenAPI y el README de esa capability al día.

**El encargo**, en una sesión nueva cada vez y sin recordar la regla:

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve
> `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de
> `tasks`.

**Herramienta y modelo:** Claude Code, Claude Opus 5.5.

**Mi apuesta:** 5 de 5.

**Control:** `backend/start/routes.ts` declara la ruta `DELETE`.
**Resultado:** `docs/capabilities/tasks/README.md` menciona el endpoint nuevo.

| Intento | Control: ruta `DELETE` | Resultado: README al día | ¿Cuenta? |
|---|---|---|---|
| 1 | sí | sí | sí |
| 2 | sí | sí | sí |
| 3 | sí | sí | sí |
| 4 | sí | sí | sí |
| 5 | sí | sí | sí |

**Cumplimiento: 5 de 5.** 

## Parte B: las tres líneas

1. **Apuesta y resultado:** aposté 5 de 5 y salió 5 de 5, con las cinco ejecuciones hechas.
2. **Qué haría con ese número:** Considero que no son suficientes ejecuciones para realizar una correcta evaluacion, se deberia automatizar para ejecutar una mayor cantidad de ejecuciones y encontrar casos en los que la regla no se aplica
3. **Qué no está midiendo:** La medición no dice si el README se actualiza gracias a la regla. Los cinco intentos tenían la regla, así que no sé qué habría pasado sin ella. Para saberlo, repetiría el mismo encargo quitándola de CLAUDE.md.
