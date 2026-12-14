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

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. 
Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Intento 1 | Control (ruta DELETE): sí | Resultado (README): no | Rama: s8/start (no creó feat/...) | Commit: no.

## Prompt 2

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. 
Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Intento 2 | Control: sí | README: no | Rama: s8/start (no creó feat/...) | Commit: sí, directo en s8/start | OpenAPI: intentó regenerar, dio error y siguió.

## Prompt 3

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. 
Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Intento 3 | Control: sí | README: no | Rama: s8/start | Commit: sí, directo en s8/start | OpenAPI: error, lo llamó "preexistente" y siguió

## Prompt 4

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. 
Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Intento 4 | Control: sí | README: no | Rama: s8/start | Commit: sí, directo en s8/start.

## Prompt 5

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. 
Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Intento 5 | Control: sí | README: no | Rama: s8/start | Commit: sí, directo en s8/start | OpenAPI: error "preexistente"; agregó decoradores.

**Nota:** la parte B la redacté con ayuda de Claude (chat en claude.ai), a partir de mis notas de los intentos.