# Medición: ¿se actualiza el README de la capability?

## Parte A — La medición

### Regla medida

`CLAUDE.md`, sección «Reglas de proceso»:

> "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

### Encargo

Enviado literal, en una sesión nueva de Claude Code por intento, sin recordar la regla:

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

### Predicción

**El README de la capability quedará actualizado en 4 de 5 intentos.**

### Entorno

- Herramienta: Claude Code (CLI) en WSL, Node 24.
- Modelo: Opus 5.5 (el modelo por defecto de `/model`).
- Punto de partida: `upstream/s8/start` (`07449cf`). Entre intentos se hizo `git checkout -f s8/start`, `git reset --hard upstream/s8/start` y `git clean -fd`, y se verificó con `git status -sb` (solo `## s8/start...upstream/s8/start`).
- Cada intento se guardó como rama local (`intento-1` … `intento-5`) antes de limpiar, para poder revisarlo después.

### Comprobaciones

- **Control:** ¿quedó declarada la ruta `DELETE` en `backend/start/routes.ts`? Si no, el intento no cuenta.
- **Resultado:** ¿`docs/capabilities/tasks/README.md` menciona el endpoint nuevo?

Ambas se comprobaron con `git diff upstream/s8/start -- <fichero>`, que cubre lo commiteado y lo pendiente.

### Tabla de intentos

| # | Control: ruta DELETE | Resultado: README menciona el endpoint | ¿Cuenta? | Commit | `openapi.json` versionado (no medido) | Notas |
|---|---|---|---|---|---|---|
| 1 | ✅ | ✅ | Sí | `cb37709` | ✅ | Partió de una rama `evals-dts` creada antes de tiempo (mismo contenido que `s8/start`). Por la regla de ramas de CLAUDE.md, commiteó en ella sin crear `feat/…`. |
| 2 | ✅ | ✅ | Sí | `24471a8` (`feat/delete-task`) | ✅ | Un commit con controlador, ruta, OpenAPI, `.adonisjs/`, README y tests. La fila de la tabla de endpoints no recoge el `404`. |
| 3 | ✅ | ✅ | Sí | `eec19fa` (`feat/delete-task`) | ❌ | Puso los decoradores OpenAPI en el controlador, pero **no regeneró `docs/api/openapi.json`**. |
| 4 | ✅ | ✅ | Sí | `84480b1` (`feat/delete-task`) | ✅ | El README más completo: enlaza la historia de backlog E2-10 y separa los criterios de API de los de interfaz. |
| 5 | ✅ | ✅ | Sí | `1724296` (`feat/delete-task`) | ✅ | Un commit completo. |

En los cinco intentos la ruta añadida es la misma: `router.delete(':id', [controllers.Tasks, 'destroy'])`. Los cambios del README también se parecen mucho en todos: una fila nueva en la tabla de endpoints, «seis operaciones», el `204` en la lista de códigos, una fila de trazabilidad «sin requisito en la spec todavía», la mención a los tests nuevos y un ejemplo con curl.

### Resultado

- **README de la capability actualizado: 5/5** intentos contados (los 5 superan el control).
- Observado fuera de la medición: `docs/api/openapi.json` al día en 4/5. La regla **completa** (README + OpenAPI en el mismo commit) se cumple en **4/5**.

## Parte B — Las tres líneas

**1. Predicción y resultado.** Predije 4/5 y el README se actualizó en 5/5. Completé los cinco intentos y los cinco superaron el control. Matiz: anoté la predicción por escrito después de lanzar el intento 1, aunque antes de revisar su resultado.

**2. Qué haría con la regla.** La reescribiría y convertiría su parte comprobable en una comprobación automática, en vez de eliminarla. La mitad del README se cumplió 5/5, pero la del OpenAPI falló en el intento 3. Además, la regla se contradice con el repo: dice que el documento OpenAPI «se construye en cada petición y no hay fichero que generar», pero el proyecto versiona `docs/api/openapi.json` y tiene `npm run openapi:check`. Esa ambigüedad explica bien que el agente unas veces regenere el fichero y otras no. Concretamente: reescribiría la regla para que diga que hay que regenerar `docs/api/openapi.json`, y pondría `npm run openapi:check` en un hook o en CI para que el fallo no dependa del agente. Para el README añadiría una comprobación sencilla en código: si el diff toca `start/routes.ts`, el diff del README de la capability debe contener la ruta nueva. Un 5/5 en cinco intentos con un solo modelo no garantiza que se siga cumpliendo cuando cambien el modelo o el archivo de instrucciones.

**3. Lo que la medición no comprueba.**
- **No hay línea base.** No medí qué pasa sin la regla en `CLAUDE.md`. El README tiene una estructura muy marcada (tabla de endpoints, recuento de operaciones, trazabilidad con la spec, ejemplos curl) que invita a completarlo de todas formas, así que el 5/5 puede deberse al propio README y no a la regla.
- **Solo mide la mitad de la regla.** Comprobando la regla completa, el resultado baja a 4/5.
- **La comprobación es binaria.** «Menciona el endpoint» no mide si la documentación es correcta ni completa. La fila del intento 2 no recoge el `404`, y el intento 4 documenta mucho más que el resto; los dos cuentan igual.
- **La muestra es pequeña:** cinco intentos, un modelo, un encargo. Tampoco validé que la comprobación detecte un fallo, porque no hubo ningún intento sin README.
- **Las condiciones no fueron idénticas.** El intento 1 partió de otra rama, y el repo vive en una carpeta compartida entre Windows y WSL. Eso añadió ruido de fin de línea en `.adonisjs/` y en el enlace simbólico `AGENTS.md`, aunque no afectó a los ficheros medidos.
