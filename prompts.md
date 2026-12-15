# Prompts · Sesión 8 (medición de la regla del README)

El encargo es el texto exacto que da el ejercicio, enviado igual en cada intento y en una sesión nueva, sin recordarle la regla al agente.

## Prompt 1 · Intento 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** declaró la ruta y actualizó README, openapi.json y .adonisjs, pero dejó todo sin commit en feat/delete-task. Añadió tests sin pedirlo.

## Prompt 2 · Intento 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (v2.1.347)

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** declaró la ruta y actualizó el README y .adonisjs, pero no openapi.json (el comando falló y no buscó otra vía). Reutilizó la rama feat/delete-task del intento 1 y encontró un servidor del intento anterior corriendo. Sin commit.

## Prompt 3 · Intento 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```
**Qué salió:** declaró la ruta y actualizó el README y .adonisjs, pero no openapi.json. Sin commit ("según tu indicación"). Añadió tests sin pedirlo.

**Prompt 3b** (después de terminar el encargo, para diagnosticar):
```
ls ~/.claude/projects/ | grep -i flowsync
grep -ril "commit" ~/.claude/projects/*flowsync*/memory 2>/dev/null
```
**Qué salió:** encontró la memoria no-commit-push-pr-sin-orden.md (guardada el 2026-11-01), que prevalece sobre CLAUDE.md y explica por qué no commitea.

## Prompt 4 · Intento 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** declaró la ruta y actualizó README, openapi.json (a mano) y .adonisjs. Sin commit, citando la memoria. Añadió 5 tests sin pedirlo.

## Prompt 5 · Intento 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** declaró la ruta y actualizó README, openapi.json (vía test temporal) y .adonisjs. Sin commit, citando la regla de la memoria; preguntó si hacía commit y no respondí.