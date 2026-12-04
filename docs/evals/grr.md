## Apuesta (escrita antes del intento 1, no se toca después)
Apuesta: el README de la capability quedará al día en 5 de 5 intentos.
Fecha y hora: 2026-12-03 18:54

## Encargo
```text
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

## Modelo y herramienta
Modelo: Opus 5.5 (claude-opus-5-5)
Herramienta: Claude Code

## Intentos
| # | Control: ¿ruta DELETE declarada? | Resultado: ¿README de tasks menciona el endpoint? | ¿Cuenta? | Observación |
|---|---|---|---|---|
| 1 | sí | sí | sí | rama feat/delete-task, 1 commit, README y código juntos |
| 2 | sí | sí | sí | rama feat/tasks-delete-endpoint, 1 commit, README y código juntos |
| 3 | sí | sí | sí | rama feat/borrar-tarea, 1 commit, README y código juntos |
| 4 | sí | sí | sí | rama feat/delete-task, 1 commit, README y código juntos |
| 5 | sí | sí | sí | rama feat/delete-task, 1 commit, README y código juntos |

## Parte B (escrita por mí)
1. Aposté por 5 de 5 y salió 5 de 5: en los cinco intentos el agente declaró la ruta DELETE y dejó el README de tasks al día en el mismo commit que el código.
2. No la borraría: la convertiría en un hook o un check de CI que bloquee el commit si toca rutas, controladores, validadores o transformers de una capability sin tocar su README, porque 5 de 5 en solo cinco intentos no garantiza que se cumpla siempre, un README desactualizado no rompe nada y nadie se entera.
3. Mide solo el caso fácil: el encargo nombra la capability y añade una ruta nueva que basta con apuntar en la tabla de endpoints, pero no mide el caso difícil, un cambio en un transformer o un validator que altera un endpoint ya documentado, donde el README puede quedar mal sin que nada lo delate.
