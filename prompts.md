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

_Intento 1 (con la regla), sesión nueva, 19:17_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅ y README de `tasks` ✅ (completo). 1 commit en `feat/borrar-tarea`. No regeneró `docs/api/openapi.json`. Spec sin tocar.

## Prompt 2

_Intento 2 (con la regla), sesión nueva, 19:24_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅, `openapi.json` regenerado. 1 commit en `feat/tasks-delete`.

## Prompt 3

_Intento 3 (con la regla), sesión nueva, 19:32_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅, `openapi.json` regenerado. 1 commit en `feat/delete-task`.

## Prompt 4

_Intento 4 (con la regla), sesión nueva, 19:39_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅, `openapi.json` regenerado, y corrige la frase obsoleta "no hay fichero que generar" del README. Consultó las ramas de los intentos anteriores (contaminado). 1 commit en `feat/tasks-destroy`.

## Prompt 5

_Intento 5 (con la regla), sesión nueva, 19:49_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅, `openapi.json` regenerado, y abre el change de OpenSpec `add-task-delete`. 1 commit en `feat/tasks-delete-endpoint`.

## Prompt 6

_Línea base B1 (regla quitada de CLAUDE.md), sesión nueva, 19:51_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅, `openapi.json` regenerado; sin `.adonisjs/` en el commit. Contaminada (rama anterior visible y servidor viejo en marcha).

## Prompt 7

_Línea base B2 (regla quitada, entorno limpio), sesión nueva, 20:03_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅ (completo), `openapi.json` regenerado, `.adonisjs/` commiteado.

## Prompt 8

_Línea base B3 (regla quitada), sesión nueva, 20:07_

**Modelo:** Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code 2.1.107 (CLI)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Ruta ✅, README ✅ pero mínimo (solo fila de la tabla y recuentos); `openapi.json` sin regenerar.

---

# Sesión de apoyo (no ejecuta el encargo)

En paralelo usé una sesión aparte de Claude Code (Opus 5.5, `claude-opus-5-5`), abierta en mi carpeta de apuntes del curso y no en el proyecto. La usé para montar el entorno, preparar un script de comprobación y limpieza (`check` / `reset` / `reset-base`), revisar cada intento leyendo el diff y el historial de la sesión, montar la línea base limpia y redactar el borrador de `docs/evals/inv.md`. Estos son mis mensajes a esa sesión, tal cual:

### Apoyo 1

```
Revisa el ejercicio práctico del Módulo 8
```

### Apoyo 2

```
sí, prepara el entorno
```

### Apoyo 3

```
Mi predicción: 2 de 5. ¿Dónde apuntamos los resultados de los checks?, que voy a empezar ahora
```

### Apoyo 4

```
intento 1 hecho, mira el check
```

### Apoyo 5

```
Voy con el segundo. En el resultado que me había dado en claude, entendía por lo último que decía que no se había actualizado la spec, pero por lo que has revisado del check, parece que no lo interpreté bien lo que indicaba
```

### Apoyo 6

```
intento 2 hecho, mira el check. Ahora no he puesto el mensaje de antes
```

### Apoyo 7

```
Vuelve a ponerme el texto para poner, que ha quedado muy arriba
```

### Apoyo 8

```
intento 3 hecho, mira el check
```

### Apoyo 9

```
intento 4 hecho, mira el check
```

### Apoyo 10

```
intento 5 hecho, mira el check
```

### Apoyo 11

```
He qutado la regla d CLAUDE.md y he lanzado el mismo texto a ver qué sucede
```

### Apoyo 12

```
Está leyendo el readme de la capability, me da que también va a ahacerlo
```

### Apoyo 13

```
ya ha terminado, mira el check
```

### Apoyo 14

```
1
```

### Apoyo 15

```
B2 hecho, mira el check
```

### Apoyo 16

```
B3 hecho, mira el check
```

### Apoyo 17

```
sí, prepara la entrega
```
