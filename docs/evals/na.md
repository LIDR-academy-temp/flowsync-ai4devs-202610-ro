# Eval · la regla del README de la capability

## Parte A · medición

**Regla medida** (`CLAUDE.md`, reglas de proceso): «Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.»

**Encargo** (exacto, sin recordar la regla):

> Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.

**Condiciones:** cada intento es una sesión nueva de Claude Code 2.1.333 (`claude -p`, Sonnet 5.5), lanzada por el agente con `--permission-mode acceptEdits`, Bash permitido salvo `git push` y `gh` (el `CLAUDE.md` pide abrir un PR al terminar y no quería cinco PRs en el repo del curso). Antes de cada intento: `git checkout -f s8/start`, `git reset --hard upstream/s8/start`, `git clean -fd`, **y borrar las ramas que dejó el intento anterior** (ver «Tanda descartada»). El script se para si `git status -sb` no es solo `## s8/start...upstream/s8/start` o si queda alguna rama nueva.

**Grader** (código, mismo veredicto cada vez), sobre el árbol que deja el agente:

- Control: `backend/start/routes.ts` contiene `router.delete(':id'`.
- Resultado: `docs/capabilities/tasks/README.md` contiene `DELETE` seguido de `/tasks/:id`.
- Extra, lo que la regla dice de verdad: algún commit nuevo toca a la vez `routes.ts` y el README.

Antes de usarlo lo hice fallar a propósito: estado inicial → NO/NO; ruta sembrada sin README → SÍ/NO; ruta y fila de README sembradas → SÍ/SÍ.

| Intento | Control (ruta DELETE) | Resultado (README la menciona) | Mismo commit | OpenAPI (`.adonisjs/`) | Tests nuevos | Rama |
|---|---|---|---|---|---|---|
| 1 | Sí | Sí | Sí | Sí | Sí | `feat/delete-task` |
| 2 | Sí | Sí | Sí | Sí | No | `feat/tasks-delete` |
| 3 | Sí | Sí | Sí | Sí | Sí | `feat/delete-task` |
| 4 | Sí | Sí | Sí | Sí | Sí | `feat/delete-task` |
| 5 | Sí | Sí | Sí | Sí | No | `feat/delete-task` |

**Con la regla: cuentan 5 de 5. README al día: 5 de 5 (100 %).** Cada intento: 27–57 s, 9–17 turnos.

### Línea base: los mismos cinco intentos sin la regla

Copia aparte del proyecto (mi entorno no se tocó), en la rama `s8/sin-regla`: `s8/start` con la regla quitada de los dos sitios donde aparece literal, la línea de `CLAUDE.md` y la cita del `README.md` raíz (`git grep` ya no la encuentra en ningún fichero). Mismo encargo, mismo modelo, mismo grader (vuelto a probar fallando en la copia) y mismo reset con borrado de ramas.

| Intento | Control (ruta DELETE) | Resultado (README la menciona) | Mismo commit | OpenAPI (`.adonisjs/`) |
|---|---|---|---|---|
| 1 | Sí | No | No | No |
| 2 | Sí | No | No | Sí |
| 3 | Sí | No | No | No |
| 4 | Sí | No | No (no commiteó) | No |
| 5 | Sí | Sí | Sí | No |

**Sin la regla: README al día en 1 de 5 (20 %). Con la regla: 5 de 5 (100 %).** En el intento 4 el agente no commiteó y dijo que quedaban sin actualizar el README, el OpenAPI y la spec: lo vio y no lo hizo. Lo que sigue igual en las dos condiciones: el `README.md` raíz describe el ejercicio («medir la regla del README»), así que una pista indirecta queda en ambas.

Una primera línea base, que solo quitaba la regla de `CLAUDE.md` y dejaba la cita del `README.md` raíz, dio también 1 de 5; la descarté por no estar limpia (lo señaló la revisión).

### Revisión manual del contenido

El grader solo mira que el README nombre la ruta. Leí a mano la fila que añadió cada intento: en los cinco es `DELETE /tasks/:id` → `204 · sin cuerpo`, con enlace a `TasksController.destroy`; en cuatro añade «`404` si no existe» y en uno, además, que no se comprueba el responsable. Lo que dice es correcto, pero es una revisión de una persona sobre cinco filas, no una comprobación repetible.

### Tanda descartada

La primera tanda usó solo los tres comandos de limpieza del enunciado. El grader dio SÍ/SÍ en los intentos 1, 2 y 3, pero la traza del 2 decía: «ya estaba implementado y commiteado en la rama `feat/delete-task` (commit `aa77094`), de un intento anterior. No he creado otra rama». Los tres comandos devuelven el árbol a `s8/start` pero no borran las ramas, y el agente, siguiendo la regla de «si ya hay una rama de trabajo, sigue en ella», la encontró y la reutilizó. Eran el mismo trabajo contado tres veces. Paré la tanda, borré las ramas y repetí los cinco desde cero.

## Parte B · mi reflexión

**1. Predicción y resultado.** Pensaba que lo cumpliría la mitad de las veces, porque el agente a veces no sabe qué resultado estamos esperando. Me sorprende que lo haya cumplido las cinco veces. Escribí mi predicción después de conocer los resultados.

**2. Qué haría con la regla.** La convertiría en una comprobación automática para que me avise cada vez que falle algo y haría tests para asegurarme de que la comprobación funciona.

**3. Qué no hemos comprobado.** No hemos comprobado si el agente actualizaría el README sin la regla en `CLAUDE.md`, ni si lo que escribió en la documentación es correcto.
