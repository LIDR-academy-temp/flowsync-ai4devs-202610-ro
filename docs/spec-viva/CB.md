# Especificación viva de cuentas y acceso de FlowSync

## Purpose

El módulo permite crear una cuenta, iniciar y cerrar sesión y consultar el perfil propio. Controla el acceso a las pantallas y autentica las operaciones protegidas de la API.

## Requirements

Borrador del comportamiento actual basado en la lectura del código. Los resultados de extremo a extremo siguen pendientes de prueba.

### Requirement: Registro de usuarios

FlowSync SHALL permitir crear una cuenta con email, contraseña y confirmación. El nombre completo SHALL ser opcional en pantalla. La API SHALL exigir la clave `fullName` con un valor de texto o `null`, un email válido y único de hasta 254 caracteres y dos contraseñas de entre 8 y 32 caracteres que coincidan.

#### Scenario: Alta con el nombre en blanco

- **WHEN** una persona envía el formulario con el nombre en blanco, un email nuevo y dos contraseñas válidas e iguales
- **THEN** el frontend envía `fullName: null`, la API devuelve `200` con `{ data: { user, token } }` y el frontend guarda el token y abre el perfil

#### Scenario: Confirmación distinta en pantalla

- **WHEN** las contraseñas difieren al enviar el formulario
- **THEN** el frontend muestra el error en la confirmación y omite la petición

#### Scenario: Datos de registro inválidos

- **WHEN** la API recibe un alta sin la clave `fullName` o con otro incumplimiento de validación, como un email que el validador detecta como duplicado
- **THEN** devuelve `422` con `{ errors: [...] }` y, si la petición proviene del formulario, el frontend presenta los errores asociados a los campos visibles

### Requirement: Inicio de sesión

FlowSync SHALL permitir iniciar sesión con email y contraseña. La API SHALL validar un email de hasta 254 caracteres con formato válido y una contraseña de tipo cadena antes de verificar las credenciales.

#### Scenario: Credenciales correctas

- **WHEN** se envían credenciales válidas
- **THEN** la API emite un token nuevo y devuelve `200` con `{ data: { user, token } }`, y el frontend, si inició la petición, guarda el token y abre el perfil

#### Scenario: Credenciales incorrectas

- **WHEN** la entrada supera la validación inicial y las credenciales son incorrectas
- **THEN** la API devuelve `400` con `{ errors: [{ message }] }` y, si la petición proviene del formulario, este muestra «El email o la contraseña no son correctos.»

#### Scenario: Entrada inválida

- **WHEN** la entrada incumple las reglas de validación inicial
- **THEN** la API devuelve `422` con `{ errors: [...] }` y, si la petición proviene del formulario, este presenta los errores asociados a los campos visibles

### Requirement: Restauración de sesión

El frontend SHALL conservar el token en el almacenamiento local del navegador y validarlo mediante una consulta autenticada del perfil al cargar la aplicación. Las pantallas sujetas al control de acceso SHALL mostrar un cargador mientras se resuelve la consulta.

#### Scenario: Carga sin token guardado

- **WHEN** se carga la aplicación sin un token guardado
- **THEN** el frontend comienza en estado anónimo y omite la consulta de restauración

#### Scenario: Token aceptado

- **WHEN** la consulta de restauración con el token guardado devuelve el perfil con `200`
- **THEN** el frontend conserva el token, guarda el usuario devuelto en memoria y habilita la sesión

#### Scenario: Token rechazado

- **WHEN** la consulta de restauración devuelve `401`
- **THEN** el frontend borra el token guardado, limpia la sesión en memoria y pasa a estado anónimo. La pantalla de inicio de sesión muestra «Tu sesión ha caducado. Vuelve a iniciar sesión.» cuando se accede a ella

#### Scenario: Fallo de conexión u otro error distinto de 401

- **WHEN** la consulta de restauración falla por un motivo distinto de un `401`
- **THEN** el frontend limpia la sesión en memoria, conserva el token guardado y muestra un aviso si se llega al inicio de sesión. Una nueva carga vuelve a intentar la restauración

### Requirement: Vigencia de los tokens de acceso

**Requisito provisional, pendiente de clasificación.** Como descripción de la configuración actual, la API SHALL emitir los tokens de registro e inicio de sesión sin asignar una fecha de expiración. La formulación recoge el comportamiento que indica el código y queda pendiente de aprobación como contrato.

#### Scenario: Emisión con la configuración actual

- **WHEN** el registro o el inicio de sesión inserta correctamente un token con la configuración actual
- **THEN** el proveedor registra el token con `expires_at` nulo. La comprobación en persistencia está pendiente

### Requirement: Cierre de sesión

Al pulsar «Cerrar sesión», el frontend SHALL borrar la sesión local antes de esperar el resultado de la petición de revocación. La API SHALL acotar el borrado al token que autentica esa petición.

#### Scenario: Revocación completada

- **WHEN** se pulsa «Cerrar sesión» con un token en memoria y el servidor revoca ese token
- **THEN** el frontend borra el token guardado, limpia el usuario y vuelve al inicio de sesión. La API devuelve `200` con `{ message: "Logged out successfully" }` y una petición protegida posterior con el token revocado recibe `401`

#### Scenario: Fallo observado por el cliente

- **WHEN** se pulsa «Cerrar sesión» y la petición de revocación falla desde el punto de vista del cliente
- **THEN** el frontend completa el cierre local y vuelve al inicio de sesión sin mostrar un aviso por ese fallo

### Requirement: Consulta del perfil propio

La API SHALL devolver el perfil del usuario que autentica la petición. La pantalla SHALL presentar el perfil en modo de consulta y ofrecer «Cerrar sesión» como única acción.

#### Scenario: Consulta autenticada por API

- **WHEN** la API recibe una consulta de perfil con un token Bearer válido
- **THEN** devuelve `200` con `{ data: { id, fullName, email, createdAt, updatedAt, initials } }` del titular del token

#### Scenario: Visualización del perfil

- **WHEN** una persona autenticada accede a su perfil
- **THEN** la pantalla muestra sus iniciales, email, fecha de alta en formato largo y nombre, o «Sin nombre» si el valor es `null`, y ofrece la acción de cerrar sesión

### Requirement: Protección de pantallas

El frontend SHALL reservar el perfil para el estado autenticado y las pantallas de registro e inicio de sesión para el estado anónimo. Mientras se restaura una sesión, SHALL mostrar un cargador antes de decidir el acceso.

#### Scenario: Visita anónima al perfil

- **WHEN** una persona en estado anónimo abre el perfil
- **THEN** el frontend la redirige al inicio de sesión

#### Scenario: Visita autenticada al inicio de sesión o al registro

- **WHEN** una persona en estado autenticado abre el inicio de sesión o el registro
- **THEN** el frontend la redirige al perfil

#### Scenario: Visita a la raíz o a una dirección desconocida

- **WHEN** se abre la raíz o una dirección que el frontend no reconoce
- **THEN** el frontend aplica el control de acceso del perfil y la visita termina en el perfil si el estado es autenticado o en el inicio de sesión si es anónimo

### Requirement: Protección de operaciones de la API

La API SHALL exigir un token Bearer válido para consultar el perfil y cerrar sesión. La API SHALL permitir el registro y el inicio de sesión sin autenticación previa.

#### Scenario: Petición protegida sin autenticación válida

- **WHEN** se solicita el perfil o el cierre de sesión con un token ausente o rechazado
- **THEN** la API devuelve `401` con `{ errors: [{ message }] }` antes de ejecutar el controlador

#### Scenario: Petición pública válida sin token

- **WHEN** se envían datos válidos de registro con un email nuevo, o credenciales válidas de inicio de sesión, sin adjuntar token
- **THEN** la API devuelve `200` con `{ data: { user, token } }`

## Requisitos generados y comprobados

- Requisitos generados: 8.
- Requisitos comprobados personalmente por el alumno: 0.

## Incoherencias detectadas

- **El aviso de caducidad atribuye una causa que el código HTTP no identifica.** El cliente traduce cualquier `401` como «Tu sesión ha caducado». Un token revocado o la ausencia de credenciales pueden producir el mismo código. La vigencia de dos horas corresponde a la sesión por cookie.

### Diferencias legítimas entre frontend y backend

- **Nombre opcional en pantalla.** El formulario permite dejarlo en blanco y envía `fullName: null`. La API distingue entre un valor nulo y una clave ausente.
- **Cierre local y revocación remota.** El frontend limpia la sesión local de inmediato. Ante un fallo de la petición, la vuelta al inicio de sesión deja indeterminado el resultado de la revocación.
- **Pantallas y operaciones de la API.** React decide qué pantalla mostrar con el estado local. El servidor autentica cada petición protegida. Las pantallas de registro e inicio de sesión redirigen a quien ya tiene sesión, mientras que las operaciones públicas de la API carecen de esa restricción.
- **Formas de respuesta.** El cierre devuelve `message` directamente. Registro, inicio de sesión y perfil envuelven su contenido en `data`.

## Comportamientos pendientes de clasificar

- **Alta parcialmente completada.** La creación de la cuenta precede a la emisión del token. Si esta falla, la cuenta podría quedar creada. El resultado requiere prueba y aclaración antes de incorporarlo al contrato.
- **Vigencia como contrato.** La escritura de un valor nulo se desprende de la configuración y del proveedor instalado. Queda pendiente decidir si la ausencia de fecha es una condición contractual.
- **Estado entre pestañas y revocación externa.** Una pestaña con el perfil en memoria podría seguir mostrándolo después de una revocación. Se debe observar qué muestra antes y después de recargar y qué responde entretanto la API.
- **Revocación ante fallos de transporte.** El error visible al cliente no permite determinar si la solicitud llegó ni si el borrado se completó. Se requiere confirmar el resultado remoto de cada caso antes de clasificarlo como revocación o como cierre exclusivamente local.

### Pruebas pendientes en ejecución

| Requisito generado | Comprobación pendiente en ejecución |
|---|---|
| Registro de usuarios | Alta HTTP con nombre nulo, rechazo de clave omitida, persistencia y email duplicado. |
| Inicio de sesión | Respuestas completas `200`, `400` y `422`, incluidos email desconocido y contraseña incorrecta. |
| Restauración de sesión | Cargador con respuesta demorada, rechazo `401`, fallo de conexión y recuperación tras recarga. |
| Vigencia de los tokens de acceso | Inspeccionar `expires_at` para ambos flujos y comprobar aceptación tras el umbral de dos horas de la cookie. |
| Cierre de sesión | Confirmar el borrado y el rechazo posterior, petición que no llega, respuesta perdida tras el borrado, `401` y validez del segundo token. |
| Consulta del perfil propio | Verificar el JSON, su correspondencia con el titular del token y la presentación del nombre nulo. |
| Protección de pantallas | Probar acceso directo, estados de carga, destinos finales y comportamiento entre pestañas. |
| Protección de operaciones de la API | Probar ambas operaciones protegidas sin token y con token revocado, y las públicas con y sin Bearer. |

Codex ejecutó una prueba aislada de la regla de VineJS para `fullName`. La regla admite `null` y `""` y devuelve un error `required` si falta la clave. El alcance de la prueba fue la validación del campo. HTTP y persistencia siguen pendientes.
