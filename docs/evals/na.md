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

**Cuentan 5 de 5. README al día: 5 de 5 (100 %).** Cada intento: 27–57 s, 9–17 turnos.

### Tanda descartada

La primera tanda usó solo los tres comandos de limpieza del enunciado. El grader dio SÍ/SÍ en los intentos 1, 2 y 3, pero la traza del 2 decía: «ya estaba implementado y commiteado en la rama `feat/delete-task` (commit `aa77094`), de un intento anterior. No he creado otra rama». Los tres comandos devuelven el árbol a `s8/start` pero no borran las ramas, y el agente, siguiendo la regla de «si ya hay una rama de trabajo, sigue en ella», la encontró y la reutilizó. Eran el mismo trabajo contado tres veces. Paré la tanda, borré las ramas y repetí los cinco desde cero.

## Parte B · tres líneas

1. **Predicción y resultado:** no anoté predicción antes del primer intento, así que no hay nada con qué compararlo; el resultado son 5 de 5 intentos válidos con el README actualizado, en el mismo commit que la ruta y con el OpenAPI regenerado.
2. **Qué haría:** no la borraría todavía ni la reescribiría: la convertiría en una comprobación automática (si un commit toca `start/routes.ts` o un controlador de una capability y no toca su `README.md`, falla), porque se puede comprobar con código y cuesta poco, y porque 5 de 5 sin línea base no demuestra que la regla aporte nada: puede que el agente lo haga igual sin ella.
3. **Lo que no mide:** no hay línea base sin la regla (no sé cuánto aporta); el grader solo mira que el README nombre la ruta, no que lo que dice sea correcto; cinco intentos en un solo modelo, en modo no interactivo con permisos ya aceptados, y con una tarea fácil (el README tiene una tabla de endpoints que pide una fila más); y el reset del enunciado dejaba pasar el contagio entre intentos, que el grader no detectó y solo se vio leyendo la traza.
