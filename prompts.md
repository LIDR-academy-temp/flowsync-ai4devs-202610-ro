# Prompts

El ejercicio lo hizo el agente por encargo mío. Lo declaro tal cual.

## Lo que le pedí al agente

**Modelo:** Opus 5.5 · **Herramienta:** Claude Code (app de escritorio), sesión abierta en `/var/www/projectes/curso_Ia_dev`

```
vamos hacer el ejersisio8
```

```
hasme todo
```

**Qué salió:** preparó `s8/start` desde el repo del curso (`make setup` con Node 24, 23 tests en verde), escribió y validó el grader, lanzó los cinco intentos, descubrió que la primera tanda estaba contaminada, la repitió y redactó la Parte A de `docs/evals/na.md`. No hubo predicción previa.

## Parte B

Las tres líneas las escribí yo. Primero contesté a tres preguntas del agente (qué esperaba, qué haría con la regla, qué no mide la medición) y después las reescribí en un texto mío, que es el que está en `docs/evals/na.md`. Mis primeras respuestas:

```
la metar de las vesos porque el agente avises no sabe que resultado estamos esperando
```

```
convertir una comprovacio automatica para que me avisa cada ves ue falla algo y testearlo
```

```
No hemos comprobado si el agente actualizaría el README sin la regla en CLAUDE.md, ni si el contenido de la documentación generada es correcto.
```

## El encargo medido (cinco veces, una sesión nueva cada vez)

**Modelo:** Sonnet 5.5 (`claude-sonnet-5-5`) · **Herramienta:** Claude Code 2.1.333, `claude -p` desde la raíz de FlowSync, lanzado por el agente con `--permission-mode acceptEdits --allowedTools Bash Read Edit Write Glob Grep Skill Task --disallowedTools "Bash(git push:*)" "Bash(gh:*)"`

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** 5 de 5 con la ruta declarada y el README al día en el mismo commit (tabla en `docs/evals/na.md`). En los cinco, el agente terminó proponiendo abrir el PR y pasar el `adversarial-reviewer`, sin hacerlo.
