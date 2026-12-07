# Parte B: las tres líneas

## 1. Tu predicción y el resultado obtenido

**Predicción:** en 4 de cada 5 intentos, el README de la capability queda actualizado.

| Intento | Resultado | Notas |
| :-----: | :-------: | ----- |
| 1 | ✅ | Crea la funcionalidad y actualiza el README. |
| 2 | ✅ | Crea la funcionalidad, actualiza el README y además `docs/api/openapi.json`. |
| 3 | ✅ | Crea la funcionalidad y actualiza el README. |
| 4 | ✅ | Crea la funcionalidad y actualiza el README. |
| 5 | ❌ | Crea la funcionalidad pero no actualiza el README: dice que `docs/capabilities/tasks/README.md` no existía. |

**Resultado observado:** 4/5 — coincide con la predicción.

## 2. Qué harías con ese resultado

Convertir la comprobación en una verificación determinista y automática, porque la regla no se cumple el 100% de las veces y depende del criterio del agente.

## 3. Limitaciones de la medición

N/A.
