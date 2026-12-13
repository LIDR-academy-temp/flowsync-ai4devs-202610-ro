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

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
git checkout -b evals-fmj
```

**Qué salió:** creó la rama a la primera; avisó de que la convención del repo es `feat/<slug>`.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
a partir de ahora rellena los prompts en el archivos de promtp.md segun sus instrucciones
```

**Qué salió:** encontró `prompts.md`, borró el ejemplo y registró los prompts lanzados hasta ahora.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
crea el archivo docs/evals/fmj.md
```

**Qué salió:** creó la plantilla con la parte A (regla, encargo, comprobaciones, apuesta, tabla de intentos) y la parte B vacías para rellenar.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
ya he realizado los intentos en la sesion anterior asi que ahora preguntame la parte que tengo que rellenar yo. te lo voy a decir por aqui para que lo añadas a los ficheros tal cual te lo indique por aqui sin modificaciones
```

**Qué salió:** me pidió los datos que faltan en `docs/evals/fmj.md` (apuesta, tabla de intentos y las tres líneas).

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
1. apunte que haría 4 intentos bien
```

**Qué salió:** añadió la apuesta tal cual a `docs/evals/fmj.md`.

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
2 realice 5 intentos
- claude con opus 5.5
- Si quedó declarado en los 5 intentos
- El readme mencionó el endpoint en los 5 intentos
- Si contaron los 5 intentos
- obtuve el mismo resultado en todos los intentos
```

**Qué salió:** rellenó la tabla de intentos de `docs/evals/fmj.md` con esos datos.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
1 mi apuesta fue 4 y el resultado 5
2 Haría mas pruebas hasta estar seguro de que es fiable. intentaría hacer algun caso en el que fallase estudiandola más en profundidad
3 no he conseguido que diese error lo que me lleva a preguntarme si se me escapa algo.
```

**Qué salió:** copió las tres líneas tal cual en la parte B de `docs/evals/fmj.md`.

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
pon 5/5 para que este relleno todo
```

**Qué salió:** completó la línea de resultado de la parte A con 5/5.

## Prompt 9

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
si, finaliza la entrega haciendo fork en mi rama y el pull request.
```

**Qué salió:** empujó `evals-fmj` al fork y abrió el pull request contra `s8/start` del repositorio del curso.
