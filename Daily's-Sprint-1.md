## Daily 5. Fecha: 30/09/2026 - Hora: 10:50 p.m.

**Invitados:** -  
**Asistentes:** Jenny Pescador / Wilson Colmenares / Liseth Osorio

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
| :--- | :--- | :--- | :--- | :--- |
| [HU001](HU001) | Jenny Pescador | Finalización exitosa de la integración entre Flutter y Quarkus. Se validaron los casos de prueba para usuarios duplicados (correo y documento) y selección de tipo de cuenta. Inserción correcta de registros en la base de datos con alertas de confirmación. | Ninguno. | Documentar las pruebas realizadas, realizar el cierre y entrega formal de la HU001 en la Wiki/Backlog y quedar disponible para apoyar la siguiente HU del Sprint. |
| [HU002](HU002) | Wilson Colmenares | Se finalizó la integración entre la pantalla de inicio de sesión en Flutter y el endpoint de autenticación en Quarkus. Se ajustaron los mensajes mostrados al usuario para credenciales correctas e incorrectas, se implementó la lógica para diferenciar el acceso según el tipo de usuario (paciente, profesional o administrador) y se realizaron las pruebas finales del flujo completo. | Ninguno. | HU002 finalizada. |
| [HU006](HU006) | Liseth Osorio | Se realizaron nuevas pruebas de la HU006. El backend MediAgenda quedó ejecutándose correctamente con Quarkus y PostgreSQL y el endpoint GET /api/especialidades fue probado directamente desde el navegador, obteniendo correctamente las cuatro especialidades registradas. En Flutter se logró ejecutar la aplicación correctamente en el emulador Pixel 7. También se configuró el consumo mediante 10.0.2.2:8080 y se agregó la configuración de Internet y usesCleartextTraffic en AndroidManifest.xml. | Persiste el problema de comunicación entre la aplicación Flutter del emulador y el backend Quarkus. La aplicación continúa mostrando “No fue posible consultar las especialidades”, aunque el endpoint funciona correctamente desde el navegador. | Dejar documentado el inconveniente de comunicación Flutter-Quarkus y continuar posteriormente con la revisión del servicio HTTP y la conexión desde el emulador. |



## Daily 4. Fecha: 28/09/2026 - Hora: 8:00 p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU001](HU001) | Jenny Pescador | Se realizaron ajustes en la pantalla de registro en Flutter: revisión de campos (documento, nombre, correo, contraseña, tipo de usuario y contacto/teléfono) y validaciones visuales para evitar datos incompletos. Verificación del envío de datos desde Flutter hacia el backend en Quarkus. | Ninguno. | Continuar con las validaciones del formulario y realizar pruebas en la app móvil con diferentes casos de datos (duplicados, formatos inválidos) antes de conectar de forma definitiva el registro con la base de datos. |
| [HU002](HU002) | Wilson Colmenares | Se avanzó en la pantalla de inicio de sesión de la aplicación móvil en Flutter y en la comunicación inicial con el backend desarrollado en Quarkus. Se realizaron pruebas de envío de correo y contraseña desde el dispositivo o emulador hacia el servicio de autenticación. | Se debe ajustar la respuesta que recibe la aplicación móvil cuando las credenciales no son válidas. | Continuar con la integración entre Flutter y el endpoint de autenticación y ajustar los mensajes que se mostrarán al usuario cuando el inicio de sesión sea correcto o incorrecto. |
| [HU006](HU006) | Liseth Osorio | Se desarrolló la parte móvil de la consulta de especialidades. Se creó el modelo Especialidad, el servicio especialidad_service.dart y la pantalla especialidades_screen.dart. También se configuró la aplicación para ejecutarse en el emulador Pixel 7 y se utilizó 10.0.2.2 para intentar acceder al backend local. | La aplicación móvil muestra el mensaje “No fue posible consultar las especialidades”, aunque el endpoint funciona correctamente desde el navegador en localhost:8080. | Revisar la comunicación entre el emulador Android y el backend Quarkus, verificar permisos de Internet y configuración de HTTP, y realizar nuevas pruebas. |


## Daily 3. Fecha: 27/09/2026 - Hora: 06:59 p.m.

**Invitados -**

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
| :--- | :--- | :--- | :--- | :--- |
| [HU001](HU001) |Jenny Pescador | Habilitación y configuración de la base de datos Postgres (`application.properties`) y prueba de consultas/tablas. Solución del error de sintaxis HQL en Quarkus. Integración del formulario Flutter con el backend realizando pruebas de persistencia con respuestas exitosas (201 Created) y manejo de errores (400 Bad Request). | Ninguno. | Realizar la batería final de pruebas con casos borde (campos vacíos, duplicados, contraseñas cortas), afinar detalles estéticos del formulario en Flutter y dejar lista la HU001 para la demostración del Sprint Review. |
| [HU002](HU002) | Wilson Colmenares | Creación del proyecto en Quarkus para el backend de autenticación. Implementación del formulario de inicio de sesión en Flutter con validaciones visuales para los campos de correo y contraseña obligatorios. | Ninguno. | Desarrollar el endpoint REST en Quarkus para verificar las credenciales del usuario contra la base de datos Postgres y realizar la conexión inicial Frontend-Backend. |
| [HU006](HU006) | Liseth Osorio | Se completó la configuración principal del backend de la HU006 con Quarkus y PostgreSQL. Se implementaron Especialidad, EspecialidadRepository y EspecialidadResource. También se creó la carga de datos de prueba y se verificó que el endpoint GET /api/especialidades respondiera correctamente. | La consulta funciona desde el navegador, pero todavía falta comprobar la comunicación desde la aplicación Flutter ejecutándose en el emulador Android. | Configurar el consumo del endpoint desde Flutter, realizar pruebas en el Pixel 7 y continuar con la consulta de profesionales asociados a cada especialidad. |


## Daily 2. Fecha: 23/09/2026 - Hora: 09:30 p.m.

**Invitados -**

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU001](HU001) | Jenny Pescador | Configuración del entorno de desarrollo (Java, Flutter y VS Code). Creación del proyecto en Quarkus con endpoints y validaciones. Creación del proyecto en Flutter y diseño de la interfaz gráfica del formulario de registro. | Ninguno. | Realizar la integración mediante cliente HTTP entre Flutter y Quarkus, y ejecutar pruebas del flujo completo. |
| [HU002](HU002) | Wilson Colmenares | Configuración del entorno de desarrollo (Java, Flutter y VS Code). Creación del proyecto en Flutter y diseño inicial de la pantalla de inicio de sesión con los campos de correo electrónico y contraseña. | Ninguno. | Continuar con la pantalla de inicio de sesión, implementar la validación de los campos obligatorios y del correo electrónico, y crear el proyecto en Quarkus. |
| [HU006](HU006) | Liseth Osorio | Se avanzó en el backend de la HU006 utilizando Quarkus y PostgreSQL. Se creó la entidad Especialidad, el repositorio y el recurso REST para consultar las especialidades activas. También se configuró la conexión del proyecto con PostgreSQL. | Se presentó inicialmente la necesidad de configurar correctamente el proyecto backend y la conexión con PostgreSQL. | Finalizar la configuración del backend, cargar datos de prueba y comprobar el endpoint de consulta antes de conectarlo con Flutter. |


## Daily 1. Fecha: 21/09/2026 - Hora: 09:00 p.m.

**Invitados** -

**Asistentes - <Developers> Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU001](HU001) | Jenny Pescador | Revisión de la historia de usuario y diseño del formulario de registro. Definición de los campos necesarios para registrar los datos personales, correo electrónico, contraseña y tipo de usuario. | Ninguno. | Implementar el formulario de registro y comenzar la validación de los campos obligatorios y del correo electrónico. |
| [HU002](HU002) | Wilson Colmenares | Revisión del proceso de inicio de sesión y definición de los campos necesarios para el acceso de pacientes, profesionales y administradores. | Ninguno. | Implementar la pantalla de inicio de sesión y desarrollar la validación del correo electrónico y contraseña. |
| [HU006](HU006) | Liseth Osorio | Se inició la implementación de la consulta de especialidades médicas. Se definió la estructura de la información que debe mostrar la aplicación y se crearon las primeras clases del modelo de especialidad para Flutter. | Se encuentra pendiente la conexión con el backend y la fuente de datos de las especialidades. | Continuar con la implementación del servicio de consulta y comenzar el desarrollo del backend para obtener las especialidades desde PostgreSQL. |
