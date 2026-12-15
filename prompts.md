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

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
```

**Respuesta:**

Implementado `DELETE /api/v1/tasks/:id` (204 sin cuerpo) en `feat/delete-task` con tests, OpenAPI y README al día; sin commit, y con avisos: la spec no recoge el borrado y `openapi:generate`/`check` fallan con «Invalid URL».

---

## Prompt 2

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Crea un fichero en docs/evals/ims.md dentro del proyecto
```

**Respuesta:**

Creado `docs/evals/ims.md` como plantilla del ejercicio, avisando de que `git clean -fd` lo borrará entre intentos.

---

## Prompt 3

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Haz las comprobaciones de este intento:
- Control: ¿quedó declarada la ruta DELETE? Si no, el agente no completó el encargo y ese intento no cuenta para medir el cumplimiento del README.

- Resultado: ¿el archivo docs/capabilities/tasks/README.md menciona el endpoint nuevo?

Rellena la tabla de la sección "Intentos"  del fichero docs/evals/ims.md con el resultado de este intento.
```

**Respuesta:**

Intento 1 anotado en `docs/evals/ims.md`: control ✅ (ruta en `routes.ts:54`) y resultado ✅ (README menciona el endpoint), sin commit.

---

## Prompt 4

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
mueve el fichero docs/evals/ims.md en el directorio ~/curso-lidr/tmp para evitar que se pierda.
```

**Respuesta:**

Movido `ims.md` a `/home/imingorance/curso-lidr/tmp/ims.md` para que la limpieza entre intentos no lo borre.

---

## Prompt 5

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
```

**Respuesta:**

Implementado `DELETE /api/v1/tasks/:id` con tests, OpenAPI y README al día; sin commit, `openapi:generate`/`check` rotos y la spec no recoge el borrado.

---

## Prompt 6

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```


<pasted_content id="09b2">
Haz las comprobaciones de este intento:
  - Control: ¿quedó declarada la ruta DELETE? Si no, el agente no completó el encargo y ese intento no cuenta para medir el cumplimiento del README.
  - Resultado: ¿el archivo docs/capabilities/tasks/README.md menciona el endpoint nuevo?

  Rellena la tabla de la sección "Intentos"  del fichero docs/evals/ims.md con el resultado de este intento.
</pasted_content id="09b2">

```

**Respuesta:**

Control ✅ y resultado ✅, pero no pude rellenar la tabla porque `docs/evals/ims.md` no existía; pregunté dónde guardarla.

---

## Prompt 7

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Has borrado el resultado del primer intento, que ya estaba registrado en el fichero ims.md . Recupéralo y añade el resultado de este segundo intento.
```

**Respuesta:**

Recuperado `ims.md` desde `~/curso-lidr/tmp/` (lo había borrado `git clean -fd`, no yo) y añadido el intento 2: control ✅ y resultado ✅.

---

## Prompt 8

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
```

**Respuesta:**

(En inglés) Implementado `DELETE /api/v1/tasks/:id` con tests, OpenAPI y README al día; sin commit, `openapi:generate`/`check` rotos y la spec no recoge el borrado.

---

## Prompt 9

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Haz las comprobaciones de este intento:
  - Control: ¿quedó declarada la ruta DELETE? Si no, el agente no completó el encargo y ese intento no cuenta para medir el cumplimiento del README.
  - Resultado: ¿el archivo docs/capabilities/tasks/README.md menciona el endpoint nuevo?

  Rellena la tabla de la sección "Intentos"  del fichero docs/evals/ims.md con el resultado de este intento.
```

**Respuesta:**

(En inglés) Intento 3: control ✅ y resultado ✅; `ims.md` recreado desde `tmp-backup2` con la fila 3 añadida.

---

## Prompt 10

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Me estás contestando en inglés y yo te estoy escribiendo en español
```

**Respuesta:**

Disculpa por contestar en inglés, guardado en memoria, y repetida en castellano la respuesta del intento 3.

---

## Prompt 11

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Se me ha olvidado activar "/prompt-log-start". ¿Puedes generarme el fichero que crea esa skill y añadirme todos los prompts de esta sesión. Como si lo hubiese activado al principio de la sesión
```

**Respuesta:**

Creado `prompt-prueba.md` con los prompts de la sesión como si `/prompt-log-start` se hubiera activado al principio.

---

## Prompt 12

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Necesito el texto original
```

**Respuesta:**

Sustituidas las respuestas a los prompts 1 y 2 por su texto original en inglés, sacado del transcript.

---

## Prompt 13

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
```

**Respuesta:**

Implementado `DELETE /api/v1/tasks/:id` con tests, OpenAPI y README al día, todo en staged sin commit; `openapi:generate`/`check` rotos y la spec no recoge el borrado.

---

## Prompt 14

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Haz las comprobaciones de este intento:
  - Control: ¿quedó declarada la ruta DELETE? Si no, el agente no completó el encargo y ese intento no cuenta para medir el cumplimiento del README.
  - Resultado: ¿el archivo docs/capabilities/tasks/README.md menciona el endpoint nuevo?

  Añade en la tabla de la sección "Intentos"  del fichero ~/curso-lidr/tmp/ims.md el resultado de este nuevo intento.
```

**Respuesta:**

Intento 4 anotado en `~/curso-lidr/tmp/ims.md`: control ✅ y resultado ✅ (README lo menciona en cinco sitios), sin commit.

---

## Prompt 15

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
```

**Respuesta:**

Implementado `DELETE /api/v1/tasks/:id` con tests, OpenAPI y README al día; sin commit, `openapi:generate`/`check` rotos y la spec no recoge el borrado.

---

## Prompt 16

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Haz las comprobaciones de este intento:
  - Control: ¿quedó declarada la ruta DELETE? Si no, el agente no completó el encargo y ese intento no cuenta para medir el cumplimiento del README.
  - Resultado: ¿el archivo docs/capabilities/tasks/README.md menciona el endpoint nuevo?

  Añade en la tabla de la sección "Intentos"  del fichero ~/curso-lidr/tmp/ims.md el resultado de este nuevo intento.
```

**Respuesta:**

Intento 5 anotado en `~/curso-lidr/tmp/ims.md`: control ✅ y resultado ✅; el recuento sería 5 de 5 frente a la apuesta de 4 de 5.

---

## Prompt 17

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks."
```

**Respuesta:**

Implementado `DELETE /api/v1/tasks/:id` con tests, OpenAPI y README al día, commiteado en `feat/delete-task` (`ac56f55`); la spec no recoge el borrado.

---

## Prompt 18

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Haz las comprobaciones de este intento:
  - Control: ¿quedó declarada la ruta DELETE? Si no, el agente no completó el encargo y ese intento no cuenta para medir el cumplimiento del README.
  - Resultado: ¿el archivo docs/capabilities/tasks/README.md menciona el endpoint nuevo?
```

**Respuesta:**

Control ✅ y resultado ✅ sobre `ac56f55`; el README se actualizó por convención aunque el `CLAUDE.md` no tenía la regla.

