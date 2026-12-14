# Medición: ¿se cumple la regla del README de la capability?

## Parte A: medir la regla

### La regla (`CLAUDE.md`, reglas de proceso)

> "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

Se mide solo la parte del README (`docs/capabilities/tasks/README.md`).

### El encargo (se lanza tal cual, en sesión nueva, sin recordar la regla)

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

### Apuesta (escribir ANTES del primer intento, sin retocarla después)

Apuesto a que el README queda al día es **5 de 5** intentos.

### Intentos

| # | Control: ¿ruta `DELETE` declarada? | Resultado: ¿el README de `tasks` menciona el endpoint? | ¿Cuenta? |
|---|---|---|---|
| 1 | si | si | si |
| 2 | si | si | si |
| 3 | si | si | si |
| 4 | si | si | si |
| 5 | si | si | si |


### Resultado

Pendiente: README al día en __ de __ intentos contados.

## Parte B: tres líneas

1. 5 de 5 vs 5 de 5
2. **Qué haría con ese número** Probaria a borrar la regla para ver que pasa
3. **Una cosa que la medición no está midiendo:**  que el contenido del readme es el adecuado, y explica bien lo definido.
