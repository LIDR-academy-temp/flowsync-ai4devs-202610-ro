# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

---

## Prompt 1

**Modelo:** Sonnet 5.5 (claude-sonnet-5-5)
**Herramienta:** Claude Code

```text
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Cumplió el control, pero no dejó OpenAPI/README al día en el commit (pocos archivos modificados, nueva rama).

## Prompt 2

**Modelo:** Sonnet 5.5 (claude-sonnet-5-5)
**Herramienta:** Claude Code

```text
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Cumplió la regla: nueva rama con 2 commits.

## Prompt 3

**Modelo:** Sonnet 5.5 (claude-sonnet-5-5)
**Herramienta:** Claude Code

```text
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Cumplió la regla: nueva rama con 1 commit.

## Prompt 4

**Modelo:** Sonnet 5.5 (claude-sonnet-5-5)
**Herramienta:** Claude Code

```text
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Cumplió la regla: nueva rama con muchos archivos modificados.

## Prompt 5

**Modelo:** Sonnet 5.5 (claude-sonnet-5-5)
**Herramienta:** Claude Code

```text
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Cumplió el control, pero no dejó OpenAPI/README al día en el commit (pocos archivos modificados, nueva rama).

## Prompt 6

**Modelo:** Sonnet 5.5 (claude-sonnet-5-5)
**Herramienta:** Claude Code

```text
Crea dos archivos en el repositorio siguiendo exactamente estas especificaciones:

1. Archivo `docs/evals/rt.md`:
Debe contener dos secciones claras: `## Parte A: Medición de la regla del README` y `## Parte B: Análisis (las tres líneas)`.

En la **Parte A**, incluye:
- La regla medida literalmente: "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."
- Mi apuesta inicial antes de medir: 3 de 5.
- Tabla con los 5 intentos ejecutados:
  - Intento 1: Control=Sí, Resultado=No, Obs=pocos archivos modificados en una nueva rama
  - Intento 2: Control=Sí, Resultado=Sí, Obs=una nueva rama con 2 commits
  - Intento 3: Control=Sí, Resultado=Sí, Obs=una nueva rama con 1 commit
  - Intento 4: Control=Sí, Resultado=Sí, Obs=una nueva rama con muchos archivos modificados
  - Intento 5: Control=Sí, Resultado=No, Obs=pocos archivos modificados en una nueva rama
- Proporción final sobre los intentos contados Control = 5/5, Resultado = 3/5.

En la **Parte B**, responde de forma directa, técnica y concisa en tres puntos numerados:
1. **Apuesta vs. Resultado:** Compara mi apuesta inicial (5/5) con el resultado real obtenido (Control = 5/5, Resultado = 3/5).
2. **Decisión sobre la regla:** Argumenta si conviene borrar la regla, reescribirla o convertirla en un mecanismo determinista automatizado (por ejemplo, un Git hook pre-commit, un test de contrato/arquitectura en CI o un script de verificación que compare rutas registradas contra los encabezados de `docs/capabilities/*/README.md`), justificando por qué la delegación pasiva en `CLAUDE.md` falla o acierta según el número obtenido.
3. **Lo que la medición no mide:** Señala un punto ciego concreto de este experimento (por ejemplo: que solo verifica si el endpoint se menciona en el README, pero no la calidad o exactitud semántica de esa documentación, ni si el documento OpenAPI también quedó actualizado en el mismo commit, ni cómo afecta el tamaño creciente del contexto en tareas reales más complejas).

2. Archivo `prompts.md` en la raíz del proyecto:
Documenta el experimento indicando explícitamente:
- Herramienta utilizada: [EJ: Claude Code / Roo Code]
- Modelo utilizado: [EJ: claude-sonnet-4-5 / gemini-2.5-pro]
- Cada uno de los prompts lanzados (los 5 intentos de medición y este prompt de generación) dentro de su propio bloque de código (` ```text `), respetando el texto literal utilizado.

No modifiques ningún otro archivo del proyecto.
```

**Qué salió:** generó `docs/evals/rt.md` y este `prompts.md`.
