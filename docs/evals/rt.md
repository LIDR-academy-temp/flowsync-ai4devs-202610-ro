# Evaluación RT: regla del README en CLAUDE.md

## Parte A: Medición de la regla del README

**Regla medida (literal):**

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.

**Apuesta inicial antes de medir:** 3 de 5.

| Intento | Control | Resultado | Observaciones |
|---|---|---|---|
| 1 | Sí | No | pocos archivos modificados en una nueva rama |
| 2 | Sí | Sí | una nueva rama con 2 commits |
| 3 | Sí | Sí | una nueva rama con 1 commit |
| 4 | Sí | Sí | una nueva rama con muchos archivos modificados |
| 5 | Sí | No | pocos archivos modificados en una nueva rama |

**Proporción final sobre los intentos contados:** Control = 5/5, Resultado = 3/5.

## Parte B: Análisis (las tres líneas)

1. **Apuesta vs. Resultado:** La apuesta inicial fue 3/5 y el resultado real fue 3/5 en Resultado (Control = 5/5). La apuesta acertó en la tasa de cumplimiento de la regla. El Control al 5/5 indica que el escenario siempre disparaba la regla (tocaba rutas, controladores, validadores o transformers), así que los dos fallos son incumplimientos reales y no casos fuera de alcance. Un 60 % es poco para una regla que debería cumplirse siempre.

2. **Decisión sobre la regla:** Conviene mantenerla como texto y convertirla además en un mecanismo determinista. Los dos fallos coinciden con cambios pequeños ("pocos archivos"). Es el caso en que el modelo trata el cambio como trivial y omite la documentación. La delegación pasiva en `CLAUDE.md` es probabilística: acierta en cambios grandes y falla en los pequeños, y un 3/5 no sirve como garantía. Borrar la regla perdería el 60 % que sí se cumple. Reescribirla solo cambia la redacción, sin ofrecer ninguna garantía. Lo recomendable es un script de verificación, ejecutado en un hook `pre-commit` y en CI, que compare las rutas registradas (`node ace list:routes` o `.adonisjs/`) con los encabezados de `docs/capabilities/*/README.md`, y que falle si el diff toca rutas, controladores, validadores o transformers sin tocar el README de la capability ni el diff de `.adonisjs/`. La regla de `CLAUDE.md` queda como explicación de por qué existe el chequeo.

3. **Lo que la medición no mide:** El resultado es binario y solo comprueba que el commit toque el README o el OpenAPI. No mide si el contenido es correcto: un README que menciona el endpoint con parámetros o respuestas erróneas cuenta como acierto. Tampoco separa las dos mitades de la regla (OpenAPI y README) ni verifica que ambas estén en el mismo commit y no en uno posterior. Son solo 5 intentos, con una muestra demasiado pequeña para estimar una tasa. Y todos usaron tareas controladas y cortas, por lo que no mide cómo cae el cumplimiento cuando el contexto crece en tareas reales y complejas.
