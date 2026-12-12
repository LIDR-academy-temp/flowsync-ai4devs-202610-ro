# Alcance del MVP de FlowSync

## 1. El terreno que ya existe

FlowSync ya tiene cuentas de usuario: registro, login, ver el perfil propio y logout, con sesión por token.
El único concepto de producto que existe es el usuario (nombre opcional, email, contraseña) y sus sesiones.
No hay tareas, ni equipos, ni nada compartido entre usuarios: cada usuario solo se ve a sí mismo.
El MVP se apoya en estas cuentas tal como están y no vuelve a especificarlas.

## 2. El interrogatorio

### Las 5 preguntas

1. **El dolor concreto.** ¿Qué pasa hoy cuando alguien necesita saber en qué está otro, y qué coste tiene: no estar al tanto, quedarse bloqueado o pisarse el trabajo?
2. **El usuario.** ¿Quién saca el valor y quién pone el esfuerzo de mantener la información? ¿Cómo es el equipo de referencia?
3. **Lo que ya usan.** ¿Por qué no basta su herramienta actual, y qué significa exactamente "menos rollo que Jira"?
4. **El "tiempo real".** ¿Qué significa en la práctica, y qué decisión toma alguien gracias a esa inmediatez que hoy no puede tomar?
5. **Éxito y frontera.** ¿Qué tiene que cambiar en el equipo para darlo por bueno, y qué queda fuera seguro?

### Las respuestas, ya decididas

- **Dolor.** La ronda de "¿en qué estás?" se come la mitad de una daily de 15 minutos, y hay preguntas constantes por chat. Episodio: dos personas tocaron el mismo módulo la misma semana sin saberlo y se perdieron dos días. La daily no desaparece entera: la parte de bloqueos sigue y este MVP no la resuelve.
- **Usuarios.** Los compañeros del equipo, todos al mismo nivel. No hay lead ni reporte hacia arriba. Equipos remotos de 3 a 10 personas. El usuario de referencia es un **caso de estudio, no un cliente real**: 6 personas de producto SaaS, en 3 husos horarios, con un gestor de tareas pesado y una daily por videollamada.
- **Lo que ya usan.** FlowSync sustituye al gestor de tareas, no convive con él, porque convivir obliga a actualizar dos veces. "Menos rollo" significa crear una tarea y cambiarle el estado en segundos, sin configuración ni campos de más. Se renuncia a sprints, estimaciones, épicas, backlog priorizado e informes.
- **"Tiempo real".** Significa información fresca, no presencia: el estado es de la tarea, no de la persona. No es chat, ni videollamada, ni edición simultánea. La señal es un resumen que espera a que lo mires, no un aviso que interrumpe. Las decisiones que cambia son dos: no empezar algo que otra persona ya está tocando, y elegir lo siguiente sabiendo qué está libre. El estado lo teclea quien hace la tarea; no se deduce de herramientas externas.
- **Éxito.** A la semana de uso real, el equipo cancela la ronda de "¿en qué estás?" y nadie pide que vuelva. El producto ocupa un único espacio compartido, sin concepto de "equipo". Se construye una vertical fina que funcione de punta a punta.

### Las 4 contradicciones señaladas, y cómo se resolvieron

1. **"Tiempo real" frente a "resumen que espera".** Que la lista se actualice sola solo sirve en el choque raro de dos personas cogiendo lo mismo con minutos de diferencia. El caso principal ("llego por la mañana y miro") solo necesita que la lista esté al día cuando la abres. *Resolución: ver cambios sin recargar sale del alcance.*
2. **El episodio de los dos días depende de un hábito, no de la herramienta.** La colisión solo se evita si la tarea se crea o se asigna antes de empezar. *Resolución: no se da por hecho; queda como riesgo a validar.*
3. **"Sin campos obligatorios" frente a una tarea que "necesita" responsable.** *Resolución: título y responsable son obligatorios, porque una tarea sin responsable no dice quién está en qué. Para que crear siga costando segundos, el responsable viene relleno con quien crea la tarea. "Libre" significa en estado pendiente, es decir, que nadie la ha empezado. Cualquiera puede reasignarse una tarea pendiente.*
4. **Un espacio único con el registro abierto que ya existe.** Cualquiera que se registre vería las tareas del equipo. *Resolución: una instancia corresponde a un equipo, y el acceso se controla fuera del producto.*

### Supuestos finales

- Una instancia es un equipo, y el acceso se controla fuera del producto. Varios equipos, o gente en más de uno, no se contemplan.
- Las tareas no se borran: una tarea creada por error se cierra.
- Al crear una tarea, el responsable es por defecto quien la crea.
- Con roles planos, cualquiera puede reasignarse una tarea pendiente de otra persona.
- El éxito se mide preguntando al equipo al cabo de una semana, no con métricas dentro del producto.

### Riesgos a validar en la prueba de una semana

- **Riesgo #1: información vieja.** Si nadie actualiza los estados, el producto pierde el sentido. La mitigación es que actualizar cueste dos clics, no obligar a nadie.
- **Riesgo #2: trabajo que empieza sin estar en la lista.** Alguien empieza sin crear la tarea, o sin pasarla de pendiente, y la colisión vuelve a ocurrir. No se resuelve en el MVP.

## 3. Alcance

### Problema

En los equipos remotos pequeños nadie ve en qué está cada uno sin interrumpir a alguien. Eso cuesta media daily dedicada a la ronda de "¿en qué estás?" y trabajo duplicado que se descubre tarde.

### Usuarios

Miembros de equipos remotos de 3 a 10 personas, sin jerarquía. Ganan dos perfiles: quien está a punto de empezar algo y quien está a punto de preguntar. Caso de estudio de referencia: el equipo de 6 personas descrito arriba (no es un cliente real).

### Propuesta de valor

Una lista de tareas del equipo que es a la vez tu cola de trabajo y el estado de todos. Actualizarla cuesta dos clics, y quien la escribe se beneficia en el momento: la usa para decidir qué coge y deja de recibir preguntas. Sustituye al gestor de tareas, no convive con él.

### Alcance: 5 piezas

1. **Lista compartida única** con todas las tareas del espacio, visible para cualquier usuario con cuenta.
2. **Crear una tarea** con título y responsable obligatorios (el responsable viene relleno con quien la crea) y fecha de vencimiento opcional.
3. **Cambiar el estado y reasignar** desde la propia lista, sin abrir formularios.
4. **Filtrar la lista por estado.** "Qué está libre" son las tareas pendientes.
5. **Ver de un vistazo las tareas vencidas.** Una tarea sin fecha nunca aparece como vencida.

Los estados son un conjunto mínimo y fijo, no configurable. Cuáles son se decide en la spec.

### NO-alcance

Hipótesis central del MVP: *si el estado de las tareas se ve de un vistazo y actualizarlo cuesta dos clics, el equipo cancela la ronda de "¿en qué estás?"*. Cada exclusión indica qué no aporta a esa hipótesis.

- **Ver cambios sin recargar.** Para cancelar la ronda basta con que la lista esté al día cuando la abres; actualizarse sola solo ayuda en colisiones de minutos, y es la pieza más cara. *Vuelve a entrar si la prueba de una semana muestra colisiones de ese tipo.*
- **Presencia, "quién está conectado", indicadores de actividad.** El estado es de la tarea, no de la persona. Se rechaza a propósito por vigilancia, no por coste.
- **Notificaciones (push, email, Slack).** Van en contra de la forma de la señal (un resumen que espera) y vuelven a meter las interrupciones que se quieren quitar.
- **"Qué cambió desde tu última visita" o historial.** Para cancelar la ronda basta con ver el estado actual; ver la diferencia es un refinamiento.
- **Comentarios en tareas.** Acaban siendo un chat, y el "tiempo real" se definió expresamente como "no es chat".
- **Bloqueos y dependencias entre tareas.** La parte de bloqueos de la daily sigue fuera; meterla mezclaría la medición de lo único que se quiere medir.
- **Varios equipos o espacios, invitaciones.** El caso de estudio es un solo equipo; no cambia la hipótesis.
- **Roles y permisos.** Todos están al mismo nivel; los permisos solo protegen frente a alguien que no es nuestro usuario.
- **Integraciones (Git/PRs, CI, calendario, Slack) y estado deducido automáticamente.** Validarían "¿se puede deducir el estado?" en vez de "¿lo actualizan a mano?". Es otro producto, con dependencias de terceros.
- **Importar tareas del gestor actual.** La hipótesis se valida empezando de cero; importar solo prueba que la migración funciona.
- **Sprints, estimaciones, épicas, prioridad u orden manual, etiquetas, subtareas, descripción larga, adjuntos.** Es justo el "rollo" del que se huye. Cada campo más hace más lento actualizar, que es la mitigación del riesgo #1.
- **Analítica, informes, paneles.** No hay reporte hacia arriba y nadie los consumiría.
- **Filtrar por responsable, búsqueda, agrupar por persona.** Con 3 a 10 personas, la lista filtrada por estado cabe en una pantalla.
- **Borrar tareas.** Borrar es limpieza; una tarea creada por error se cierra.
- **Editar el perfil y recuperar la contraseña.** No tocan la hipótesis; el flujo de cuenta actual ya funciona.

## Parte B

1. **Los dos números:** la IA propuso 6 piezas dentro del alcance; tras mi recorte quedaron 5.

2. **Tres cosas que dejé fuera y por qué:**
   - **Ver cambios sin recargar (actualización automática):** no ayuda a validar la hipótesis central (que ver el estado de un vistazo hace cancelar la ronda de "¿en qué estás?"); para eso basta con que la lista esté al día cuando la abres. Solo cubre el caso raro de dos personas cogiendo lo mismo con minutos de diferencia, y es la pieza más cara.
   - **Comentarios en tareas:** acaban siendo un chat dentro de cada tarea, y el "tiempo real" se definió expresamente como "no es chat". No ayudan a validar si el estado de las tareas sustituye la ronda.
   - **Integraciones (Git/PRs, CI, calendario, Slack) y estado deducido automáticamente:** validarían "¿se puede deducir el estado?" en lugar de "¿el equipo lo actualiza a mano en dos clics?", que es lo que hay que comprobar. Además añaden dependencias de terceros.

3. **La exclusión de la que menos segura estoy:** ver cambios sin recargar. Chocaban lo que pedía el fundador ("más en tiempo real") contra lo que realmente valida la hipótesis ("un resumen que espera": basta con que la lista esté al día al abrirla). Lo barato frente a lo que se prometió. Entraría si en la prueba de una semana aparecen colisiones de dos personas cogiendo la misma tarea con minutos de diferencia.

**Donde la IA me discutió con razón:** señaló que "tiempo real" y "resumen que espera" no sirven para lo mismo, y que el episodio de los dos días perdidos no lo evita la herramienta sino el hábito de crear o asignarse la tarea antes de empezar. Lo segundo lo dejé como riesgo explícito a validar. También detectó que hacer obligatorio el responsable rompía su definición de "qué está libre", y tuve que redefinirlo como "en estado pendiente".
