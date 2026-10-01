### Daily 5. Fecha: 30/09/2026 - Hora: 09:30 p.m.

**Invitados -**

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU002](HU002) | Wilson Colmenares | Se finalizó la integración entre la pantalla de inicio de sesión en Flutter y el endpoint de autenticación en Quarkus. Se ajustaron los mensajes mostrados al usuario para los casos de credenciales correctas e incorrectas, y se verificó el acceso diferenciado según el tipo de usuario (paciente, profesional o administrador). | Ninguno. | Realizar pruebas finales de la historia de usuario HU002 y dejarla lista para revisión. |


### Daily 4. Fecha: 28/09/2026 - Hora: 09:30 p.m.

**Invitados -**

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU002](HU002) | Wilson Colmenares | Se avanzó en la pantalla de inicio de sesión de la aplicación móvil en Flutter y en la comunicación inicial con el backend desarrollado en Quarkus. Se realizaron pruebas de envío de correo y contraseña desde el dispositivo o emulador hacia el servicio de autenticación. | Se debe ajustar la respuesta que recibe la aplicación móvil cuando las credenciales no son válidas. | Continuar con la integración entre Flutter y el endpoint de autenticación y ajustar los mensajes que se mostrarán al usuario cuando el inicio de sesión sea correcto o incorrecto. |## Daily 4. Fecha: 28/09/2026 - Hora: 08:00 p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU001](HU001) | Jenny Pescador | Se realizaron ajustes en la pantalla de registro de la aplicación móvil desarrollada en Flutter. Se revisaron los campos de nombre, correo, contraseña y teléfono, y se continuó con las validaciones visuales para evitar el envío de información incompleta. También se verificó el envío de los datos desde la aplicación móvil hacia el backend. | Ninguno. | Continuar con las validaciones del formulario y realizar pruebas desde la aplicación móvil con diferentes datos para identificar y corregir errores antes de conectar completamente el registro con la base de datos. |
| [HU002](HU002) | Wilson Colmenares | Se avanzó en la pantalla de inicio de sesión de la aplicación móvil en Flutter y en la comunicación inicial con el backend desarrollado en Quarkus. Se realizaron pruebas de envío de correo y contraseña desde el dispositivo o emulador hacia el servicio de autenticación. | Se debe ajustar la respuesta que recibe la aplicación móvil cuando las credenciales no son válidas. | Continuar con la integración entre Flutter y el endpoint de autenticación y ajustar los mensajes que se mostrarán al usuario cuando el inicio de sesión sea correcto o incorrecto. |
| [HU006](HU006) | Liseth Osorio | Se continuó con la pantalla de especialidades médicas de la aplicación móvil. Se inició el consumo del servicio HTTP desde Flutter y se avanzó en la presentación de las especialidades activas recibidas desde el backend. | Se deben realizar ajustes en la forma en que la información recibida se muestra en la pantalla móvil. | Continuar con la integración del servicio y ajustar el diseño de la lista de especialidades para que la información se visualice correctamente en diferentes tamaños de pantalla. |


## Daily 3. Fecha: 27/09/2026 - Hora: 06:59 p.m.

**Invitados -**

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
| :--- | :--- | :--- | :--- | :--- |
| [HU001](HU001) |Jenny Pescador | Habilitación y configuración de la base de datos H2 (`application.properties`) y prueba de consultas/tablas. Solución del error de sintaxis HQL en Quarkus. Integración del formulario Flutter con el backend realizando pruebas de persistencia con respuestas exitosas (201 Created) y manejo de errores (400 Bad Request). | Ninguno. | Realizar la batería final de pruebas con casos borde (campos vacíos, duplicados, contraseñas cortas), afinar detalles estéticos del formulario en Flutter y dejar lista la HU001 para la demostración del Sprint Review. |
| [HU002](HU002) | Wilson Colmenares | Creación del proyecto en Quarkus para el backend de autenticación. Implementación del formulario de inicio de sesión en Flutter con validaciones visuales para los campos de correo y contraseña obligatorios. | Ninguno. | Desarrollar el endpoint REST en Quarkus para verificar las credenciales del usuario contra la base de datos H2 y realizar la conexión inicial Frontend-Backend. |
| [HU006](HU006) | Liseth Osorio | Definición del modelo de datos de especialidades médicas. Conexión del backend con la base de datos H2 para consultar y filtrar únicamente las especialidades en estado activo. | Ninguno (Se resolvió la definición de los campos de la entidad especialidad). | Desarrollar la integración HTTP en Flutter para consumir el endpoint de especialidades y renderizar la lista dinámica en la pantalla del paciente. |


## Daily 2. Fecha: 23/09/2026 - Hora: 09:30 p.m.

**Invitados -**

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU001](HU001) | Jenny Pescador | Configuración del entorno de desarrollo (Java, Flutter y VS Code). Creación del proyecto en Quarkus con endpoints y validaciones. Creación del proyecto en Flutter y diseño de la interfaz gráfica del formulario de registro. | Ninguno. | Realizar la integración mediante cliente HTTP entre Flutter y Quarkus, y ejecutar pruebas del flujo completo. |
| [HU002](HU002) | Wilson Colmenares | Configuración del entorno de desarrollo (Java, Flutter y VS Code). Creación del proyecto en Flutter y diseño inicial de la pantalla de inicio de sesión con los campos de correo electrónico y contraseña. | Ninguno. | Continuar con la pantalla de inicio de sesión, implementar la validación de los campos obligatorios y del correo electrónico, y crear el proyecto en Quarkus. |
| [HU006](HU006) | Liseth Osorio | Implementación inicial del listado de especialidades médicas. Se definió la estructura para mostrar el nombre, descripción y estado de las especialidades disponibles para el paciente. | Falta validar la información definitiva que será almacenada para cada especialidad. | Conectar el listado con la base de datos, mostrar únicamente las especialidades activas y realizar pruebas de consulta. |


## Daily 1. Fecha: 21/09/2026 - Hora: 09:00 p.m.

**Invitados** -

**Asistentes - <Developers> Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU001](HU001) | Jenny Pescador | Revisión de la historia de usuario y diseño del formulario de registro. Definición de los campos necesarios para registrar los datos personales, correo electrónico, contraseña y tipo de usuario. | Ninguno. | Implementar el formulario de registro y comenzar la validación de los campos obligatorios y del correo electrónico. |
| [HU002](HU002) | Wilson Colmenares | Revisión del proceso de inicio de sesión y definición de los campos necesarios para el acceso de pacientes, profesionales y administradores. | Ninguno. | Implementar la pantalla de inicio de sesión y desarrollar la validación del correo electrónico y contraseña. |
| [HU006](HU006) | Liseth Osorio | Revisión de la consulta de especialidades médicas y definición de la información que debe mostrarse al paciente, como nombre, descripción y estado de la especialidad. | Falta definir completamente la información que tendrá cada especialidad. | Diseñar e implementar el listado de especialidades médicas y preparar la conexión con la información almacenada. |
