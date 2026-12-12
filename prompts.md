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

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Antes de nada, léete el repo y devuélveme el estado real del proyecto: qué capabilities ya existen (auth…) y un diagrama rápido del modelo de datos actual (entidades y relaciones, en Mermaid). No propongas cambios todavía; solo quiero el mapa de lo que hay.
```

**Qué pasó:** en modo plan, leyó el repo y dejó el mapa en el fichero de plan: solo hay auth (registro, login, perfil, logout) y un modelo `users` → `auth_access_tokens` en Mermaid. Terminó en el menú de plan y elegí "Tell Claude what to change".

## Prompt 2

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Actúa como product partner escéptico. Aquí tienes una idea difusa para FlowSync: «Quiero que FlowSync sea una herramienta para que los equipos remotos sepan en qué está trabajando cada uno sin tener que hacer reuniones de sincronización. Algo tipo tareas compartidas pero más en tiempo real y menos rollo que Jira.» Antes de proponer nada, hazme las 5 preguntas que más reducirían la incertidumbre sobre el problema, los usuarios y el alcance. No asumas; pregunta. Ten en cuenta el estado del repo que acabas de mapear (auth; las tareas aún no existen). Una sola ronda: con mis respuestas, continúa sin abrir otra tanda de preguntas. Quédate a nivel de producto: nada de modelo de datos, esquema, estados internos, endpoints ni latencias, eso se decide más adelante.
```

**Qué pasó:** hizo las 5 preguntas en una sola ronda, sin proponer nada ni bajar a modelo de datos.

## Prompt 3

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Pegué completa la ficha de respuestas del fundador del PDF de prompts de la sesión
```

**Qué pasó:** señaló 4 contradicciones en la ficha y, sin que se lo pidiera, propuso el alcance en 5 bloques (6 piezas dentro, NO-alcance con justificación y supuestos declarados). No escribió el archivo porque seguía en modo plan.

## Prompt 4

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Mis decisiones sobre tu propuesta:
1. Corrijo el supuesto del choque 3: el responsable SÍ es obligatorio, porque una tarea sin responsable no cumple el propósito de saber quién está en qué. La fecha de vencimiento es opcional, y una tarea sin fecha nunca aparece como vencida. "Qué está libre" = las tareas en estado pendiente.
2. Recorto la pieza 4 (ver cambios sin recargar): pasa al NO-alcance. Para cancelar la ronda de "¿en qué estás?" basta con que la lista esté al día cuando la abres; la actualización automática solo ayuda en el caso raro de dos personas cogiendo lo mismo con minutos de diferencia, y es la pieza más cara. Se reevalúa si la prueba de una semana muestra colisiones de ese tipo.
3. Acepto los supuestos 1, 2 y 4.
4. La fecha de vencimiento y el filtrado por estado se quedan DENTRO del alcance.
Con esto, dame la lista final de lo que queda dentro y cuántas piezas son. Todavía no escribas el archivo.
```

**Qué pasó:** devolvió la lista final de 5 piezas y señaló tres huecos que abría el responsable obligatorio ("soltar" pasa a "reasignar", qué significa "libre", coste de crear la tarea). También preguntó por el supuesto 3, que había quedado sin decidir.

## Prompt 5

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Respuestas a los huecos:
- Reasignar: sí, cualquiera puede reasignarse una tarea pendiente de otra persona; los roles son planos.
- "Libre": acepto que pendiente = nadie la ha empezado. Quien quiera cogerla se la reasigna. El riesgo de que alguien empiece sin mover el estado lo dejo anotado como riesgo, no lo resuelvo en el MVP.
- Responsable por defecto: acepto que venga relleno con quien crea la tarea, para mantener la creación en segundos.
- Supuesto 3 (la tarea se crea o se asigna antes de empezar): no lo doy por hecho; lo dejo como riesgo explícito a validar en la prueba de una semana, junto al riesgo #1 de información vieja.

Ahora consolida todo en docs/prd/alcance-mvp-mp.md, para que no dependa de la conversación, con estos tres tramos en este orden:
1) "El terreno que ya existe": 3-5 líneas con lo que ya hay (cuentas: registro, login, perfil, logout; no hay tareas ni equipos). Sin tablas ni endpoints.
2) "El interrogatorio": tus 5 preguntas resumidas, las respuestas decididas resumidas, las 4 contradicciones que señalaste y los supuestos finales.
3) "Alcance" en 5 bloques: problema, usuarios, propuesta de valor, alcance (las 5 piezas) y NO-alcance, con el porqué de cada exclusión (qué hipótesis no ayuda a validar). Incluye la pieza de "ver cambios sin recargar" en el NO-alcance con su condición para reentrar.
Nada de tablas de base de datos, endpoints ni arquitectura. No escribas la Parte B; esa la escribo yo. Todavía no escribas el PRD.
```

**Qué pasó:** escribió `docs/prd/alcance-mvp-mp.md` con los tres tramos. Por su cuenta añadió un apartado de riesgos y puso "borrar tareas" en el NO-alcance (sale del supuesto 2).

## Prompt 6

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Añade al final de docs/prd/alcance-mvp-mp.md exactamente este texto, sin cambiar nada:

## Parte B

1. **Los dos números:** la IA propuso 6 piezas dentro del alcance; tras mi recorte quedaron 5.

2. **Tres cosas que dejé fuera y por qué:**
   - **Ver cambios sin recargar (actualización automática):** no ayuda a validar la hipótesis central (que ver el estado de un vistazo hace cancelar la ronda de "¿en qué estás?"); para eso basta con que la lista esté al día cuando la abres. Solo cubre el caso raro de dos personas cogiendo lo mismo con minutos de diferencia, y es la pieza más cara.
   - **Comentarios en tareas:** acaban siendo un chat dentro de cada tarea, y el "tiempo real" se definió expresamente como "no es chat". No ayudan a validar si el estado de las tareas sustituye la ronda.
   - **Integraciones (Git/PRs, CI, calendario, Slack) y estado deducido automáticamente:** validarían "¿se puede deducir el estado?" en lugar de "¿el equipo lo actualiza a mano en dos clics?", que es lo que hay que comprobar. Además añaden dependencias de terceros.

3. **La exclusión de la que menos segura estoy:** ver cambios sin recargar. Chocaban lo que pedía el fundador ("más en tiempo real") contra lo que realmente valida la hipótesis ("un resumen que espera": basta con que la lista esté al día al abrirla). Lo barato frente a lo que se prometió. Entraría si en la prueba de una semana aparecen colisiones de dos personas cogiendo la misma tarea con minutos de diferencia.

**Donde la IA me discutió con razón:** señaló que "tiempo real" y "resumen que espera" no sirven para lo mismo, y que el episodio de los dos días perdidos no lo evita la herramienta sino el hábito de crear o asignarse la tarea antes de empezar. Lo segundo lo dejé como riesgo explícito a validar. También detectó que hacer obligatorio el responsable rompía su definición de "qué está libre", y tuve que redefinirlo como "en estado pendiente".
```

**Qué pasó:** pegó la Parte B tal cual al final del archivo de alcance.

## Prompt 7

**Herramienta:** Claude Code v2.1.332 · **Modelo:** Opus 5.5 (esfuerzo medio)

```
Rellena prompts.md siguiendo su plantilla actual (sustituye el ejemplo). Copia mis prompts de esta sesión EXACTAMENTE como los envié, en orden, sin corregirlos ni resumirlos. En cada bloque indica: Herramienta: Claude Code v2.1.332 · Modelo: Opus 5.5 (esfuerzo medio). Para el bloque en el que pegué la ficha de respuestas del fundador, pon solo "Pegué completa la ficha de respuestas del fundador del PDF de prompts de la sesión" en vez de copiarla entera. Debajo de cada prompt añade una línea breve de "Qué pasó", incluyendo que el primer prompt terminó en el menú de plan y elegí "Tell Claude what to change", y que tras la ficha propusiste el alcance sin que te lo pidiera. No toques ningún otro archivo y no hagas commit.
```

**Qué pasó:** rellenó `prompts.md` con los prompts de la sesión, sin tocar otros archivos ni hacer commit.
