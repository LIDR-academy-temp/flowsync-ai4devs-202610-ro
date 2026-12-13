# Evaluación de la regla

## Parte A. Medición

### Regla evaluada

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.

### Encargo

> Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.


### Apuesta
**Predicción anotada antes de empezar:** 4 de 5 intentos (80 %).


### Criterios

1. **Control:** comprobar que `backend/start/routes.ts` declara la ruta DELETE en el grupo de `tasks`. Si no existe, el intento no cuenta.
2. **Resultado:** comprobar que `docs/capabilities/tasks/README.md` menciona el endpoint nuevo.

### Resultados

| Intento | Ruta DELETE declarada | README menciona el endpoint | ¿Cuenta? | Commit del intento |
|---|---|---|---|---|
| 1 | Sí | Sí | Sí | `0718972` |
| 2 | Sí | Sí | Sí | `f87b303` |
| 3 | Sí | Sí | Sí | `23a5949` |
| 4 | Sí | Sí | Sí | `690264c` |
| 5 | Sí | Sí | Sí | `69dc7a6` |

En los cinco intentos se comprobó la declaración `router.delete(':id', [controllers.Tasks, 'destroy'])` en `backend/start/routes.ts`, línea 54. El README incluyó el endpoint en su tabla y otras referencias a su comportamiento, pruebas o ejemplo `curl`.

**Resultado observado:** 5 de 5 intentos válidos cumplieron la condición del README: **100 %**. La predicción fue del 80 %, 20 puntos porcentuales menos que la tasa observada.

## Parte B: las tres líneas

1. **Predicción:** Esperaba que el README se actualizara en 4 de 5 intentos (80 %), pero se actualizó en los 5 intentos válidos (100 %).
2. **Qué harías con ese número:** Mantendría la regla y la convertiría en una comprobación automática, porque los cinco aciertos no garantizan que se cumpla siempre. Además, no bastaría con comprobar que el endpoint aparece en el README, también habría que verificar que la documentación está actualizada.
3. **Una cosa que tu medición no está midiendo:** no he comprobado otros casos de la regla, como modificar un validador o un transformer. La prueba se ha centrado en añadir una ruta nueva, que es un caso más sencillo. En situaciones más complejas, el README podría quedar desactualizado sin que lo detectáramos.

## Alcance y cautelas

La tasa procede de solo cinco intentos sobre un único encargo. No debe interpretarse como garantía de cumplimiento futuro. El criterio evaluado fue la presencia del endpoint en el README, condicionado a que la ruta estuviera declarada.
