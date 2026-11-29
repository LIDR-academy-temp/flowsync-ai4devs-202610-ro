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

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Necesito analizar el módulo de cuentas y acceso de este proyecto FlowSync.

Trabaja exclusivamente en modo de exploración. No modifiques archivos ni escribas código.

Examina backend y frontend.

Identifica los comportamientos actuales de:
- Registro de usuarios.
- Inicio de sesión.
- Cierre de sesión.
- Gestión de sesiones.
- Consulta y actualización del perfil.
- Protección de rutas.

Para cada comportamiento:
1. Explica qué sucede desde la perspectiva del usuario.
2. Identifica las peticiones y respuestas de la API.
3. Describe condiciones y restricciones.
4. Indica archivos y ubicaciones que sustentan tus hallazgos.
5. Señala inconsistencias o ambigüedades.

Distingue hechos comprobados de inferencias.

No generes todavía la especificación. Primero presenta un informe de exploración.
```

**Resultado:** Se presentó el informe de exploración de ambas capas.

## Prompt 2

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
A partir de tu exploración anterior del módulo de cuentas y acceso de FlowSync, prepara un borrador de especificación viva.

IMPORTANTE: No modifiques código ni archivos existentes. No inventes comportamientos. No incluyas funcionalidades futuras.

La especificación debe cumplir este formato:

## Purpose
Explica en una o dos frases el propósito de la funcionalidad.

## Requirements
Cada requisito debe comenzar con ### Requirement: [nombre]. Utiliza SHALL para describir el comportamiento.

Cada requisito debe contener al menos un escenario:
#### Scenario: [nombre]
- **WHEN** [condición y precondiciones]
- **THEN** [resultado observable]

Documenta tanto el comportamiento de la API como el comportamiento visible del frontend.
Utiliza español, conservando las palabras clave técnicas de la especificación.
No utilices ADDED, MODIFIED ni REMOVED.
No incluyas nombres de clases, archivos o rutas internas en los requisitos.

Distingue los comportamientos comprobados de aquellos que todavía requieren revisión.

Al final presenta:
1. Número total de requisitos generados.
2. Lista de requisitos que requieren verificación.
3. Comportamientos ambiguos que no deben convertirse todavía en requisitos definitivos.

Presenta primero el borrador en la conversación. No crees todavía ningún archivo.
```

**Resultado:** Se presentó un borrador en la conversación con ocho requisitos y veinte escenarios.

## Prompt 3

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Necesito auditar el borrador de especificación que acabas de generar.

No modifiques archivos ni código.

Realiza una revisión crítica de los 8 requisitos.

Para cada requisito:
1. Identifica la evidencia concreta en backend y frontend.
2. Indica si el escenario describe un comportamiento observable.
3. Detecta afirmaciones que sean inferencias y no hechos demostrables.
4. Identifica escenarios importantes que falten.
5. Señala contradicciones entre frontend y backend.

Presta especial atención a:
- Vigencia y expiración de tokens.
- Registro con nombre completo null.
- Fallos durante el cierre de sesión.
- Restauración de sesiones.
- Comportamiento entre pestañas.
- Protección de rutas.

No marques como verificado algo que solo hayas inferido.

Al final crea una matriz con estas columnas: Requisito | Evidencia | Estado de verificación | Duda o inconsistencia.

Distingue claramente: HECHO COMPROBADO EN CÓDIGO, PENDIENTE DE PRUEBA EN EJECUCIÓN y PENDIENTE DE ACLARACIÓN.
```

**Resultado:** Se auditó el borrador y se probó de forma aislada la regla nullable de VineJS.

## Prompt 4

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Necesito preparar la revisión humana final de la especificación.

No modifiques ningún archivo.

Para cada uno de los 8 requisitos, presenta los fragmentos de código más relevantes que sustentan su comportamiento.

Incluye:
- Nombre del archivo.
- Números de línea.
- Fragmento exacto de código.
- Qué comportamiento demuestra.
- Qué NO demuestra ese fragmento.

Prioriza los requisitos que tienen diferencias entre frontend y backend.

No presentes inferencias como hechos.

Al final, señala los 5 fragmentos que consideras más importantes para que una persona pueda revisar directamente.
```

**Resultado:** Se presentaron fragmentos y límites de evidencia para los ocho requisitos y se destacaron cinco para revisión.

## Prompt 5

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Explícame paso a paso cómo funciona la restauración de sesión en FlowSync.

Revisa:
frontend/src/auth/auth-provider.tsx
frontend/src/lib/api.ts

Quiero entender tres situaciones:
1. El usuario tiene un token guardado y el servidor lo acepta.
2. El usuario tiene un token guardado y el servidor responde 401.
3. El usuario tiene un token guardado y ocurre un error de conexión.

Para cada caso explícame qué sucede con localStorage, el usuario en memoria, qué pantalla termina viendo el usuario y si puede volver a intentar restaurar la sesión.

No modifiques ningún archivo. Utiliza fragmentos de código como evidencia.
```

**Resultado:** Se explicó la restauración ante éxito, rechazo y fallo de conexión.

## Prompt 6

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Vamos a investigar cómo funciona la vigencia de los tokens de acceso en FlowSync.

Revisa:
- backend/config/auth.ts
- backend/app/models/user.ts
- backend/app/controllers/new_account_controller.ts
- backend/app/controllers/access_tokens_controller.ts
- La implementación del proveedor de tokens instalada en node_modules.

Necesito saber:
1. Cómo se generan los tokens.
2. Si se configura una fecha de expiración.
3. Qué valor se almacena en expires_at.
4. Qué diferencia existe entre la duración de las cookies y la de los tokens API.
5. Si un token puede dejar de funcionar aunque no tenga fecha de expiración.
6. Qué sucede cuando se revoca un token.

Distingue hechos demostrables en código de comportamientos pendientes de prueba.

No modifiques archivos ni código. Presenta fragmentos de evidencia con sus números de línea.
```

**Resultado:** Se siguió el flujo de emisión, persistencia, validación y revocación en el código instalado.

## Prompt 7

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Investiga detalladamente el cierre de sesión de FlowSync.

Revisa:
frontend/src/auth/auth-provider.tsx
frontend/src/lib/api.ts
backend/app/controllers/access_tokens_controller.ts

Analiza estos escenarios:
1. El servidor recibe la petición y revoca correctamente el token.
2. La petición nunca llega al servidor.
3. El servidor revoca el token, pero se pierde la respuesta.
4. El servidor responde 401.
5. El usuario tiene dos tokens activos y cierra sesión utilizando uno de ellos.

Para cada escenario explica:
- Estado de localStorage.
- Estado del usuario en memoria.
- Estado del token en el servidor.
- Qué observa el usuario.
- Qué podría ocurrir al intentar utilizar nuevamente el token.

Distingue hechos demostrados en código de situaciones que requieren pruebas.

No modifiques archivos.
```

**Resultado:** Se documentaron cinco escenarios de cierre local y revocación remota, con sus pruebas pendientes.

## Prompt 8

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Audita la consulta del perfil y la protección de rutas en FlowSync.

Revisa frontend y backend.

Analiza:
1. Qué información devuelve el perfil.
2. Cómo identifica el servidor al usuario.
3. Qué sucede si alguien intenta acceder directamente a /profile sin autenticación.
4. Qué sucede si un usuario autenticado intenta acceder a /login.
5. Qué ocurre si alguien intenta consultar el perfil mediante la API sin token.
6. Qué diferencia existe entre proteger una pantalla y proteger una API.

Para cada caso indica:
- Comportamiento en frontend.
- Comportamiento en backend.
- Evidencia en código.
- Aspectos pendientes de prueba.

No modifiques archivos.
```

**Resultado:** Se cotejaron los campos y la identidad del perfil, los guards de React y la autenticación de la API.

## Prompt 9

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Vamos a preparar la entrega del ejercicio FlowSync.

Crea docs/spec-viva/CB.md utilizando el borrador de especificación y las auditorías anteriores.

Incluye:
1. Purpose y los 8 requisitos.
2. Los escenarios WHEN/THEN.
3. Lista de requisitos generados y comprobados.
4. Incoherencias detectadas.
5. Comportamientos pendientes de clasificar.

No inventes verificaciones humanas. Registra 8 requisitos generados y 0 comprobados personalmente por el alumno hasta este momento.

Conserva las dudas y las pruebas pendientes. No conviertas inferencias en requisitos definitivos.

Revisa prompts.md y su plantilla. Complétalo con los prompts realmente utilizados, conservando su texto exacto e indicando herramienta y modelo cuando estén disponibles. No inventes prompts ni datos faltantes.

No modifiques código, configuración ni otros archivos del proyecto.

Al terminar, muéstrame ambos archivos y un resumen de los cambios realizados.
```

**Resultado:** Se creó la especificación viva y se añadieron los prompts de esta conversación al registro.

## Prompt 10

**Modelo:** No consta el identificador exacto
**Herramienta:** OpenAI Codex

```
Revisa y corrige docs/spec-viva/CB.md siguiendo estas observaciones:

1. Revisa el requisito de vigencia de tokens. No presentes como contrato definitivo una condición cuya clasificación está pendiente.
2. En la primera lista deja únicamente: Requisitos generados: 8. Requisitos comprobados personalmente por el alumno: 0.
3. Distingue las verdaderas incoherencias de las diferencias legítimas entre frontend y backend. No clasifiques automáticamente estas últimas como errores.
4. Sustituye las referencias ambiguas a 'el asistente' por 'Codex' cuando corresponda.
5. Conserva los ocho requisitos, los veinte escenarios y las tres listas obligatorias.
6. No inventes verificaciones. No modifiques código ni otros archivos.
7. Comprueba que se respete el formato exigido por el ejercicio.

Al terminar, presenta el documento completo y un resumen de las correcciones.
```

**Resultado:** Se corrigió CB.md, se comprobó el formato de los ocho requisitos y veinte escenarios y se presentó el documento completo.
