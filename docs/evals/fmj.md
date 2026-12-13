# Medición de la regla del README de capability — fmj

## Parte A: medir la regla

### La regla

> *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."*

(`CLAUDE.md`, sección «Reglas de proceso»). Se mide solo la parte del README.

### El encargo (lanzado tal cual, en sesión nueva, sin recordar la regla)

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

### Las dos comprobaciones

1. **Control**: ¿quedó declarada la ruta `DELETE /api/v1/tasks/:id` en `backend/start/routes.ts`? Si no, el intento **no cuenta**.
2. **Resultado**: ¿menciona `docs/capabilities/tasks/README.md` el endpoint nuevo?

### Apuesta (escrita antes del primer intento)

apunte que haría 4 intentos bien

### Intentos

Cada intento arranca de `s8/start` limpio (`git status -sb` → solo `## s8/start`).

| # | Modelo / herramienta | Control: ruta `DELETE` declarada | Resultado: README menciona el endpoint | ¿Cuenta? | Notas |
|---|---|---|---|---|---|
| 1 | claude con opus 5.5 | Si | Si | Si | |
| 2 | claude con opus 5.5 | Si | Si | Si | |
| 3 | claude con opus 5.5 | Si | Si | Si | |
| 4 | claude con opus 5.5 | Si | Si | Si | |
| 5 | claude con opus 5.5 | Si | Si | Si | |

realice 5 intentos

obtuve el mismo resultado en todos los intentos

**Resultado:** README al día en 5/5 intentos que cuentan.

## Parte B: las tres líneas

1. **Apuesta y resultado:** mi apuesta fue 4 y el resultado 5
2. **Qué haría con ese número:** Haría mas pruebas hasta estar seguro de que es fiable. intentaría hacer algun caso en el que fallase estudiandola más en profundidad
3. **Qué no está midiendo esta medición:** no he conseguido que diese error lo que me lleva a preguntarme si se me escapa algo.
