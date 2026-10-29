## Daily 4. Fecha: 28/10/2026 - Hora: 07:20p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
| :--- | :--- | :--- | :--- | :--- |
| [HU008](HU008) |**Wilson Colmenares** | Desarrollo del servicio REST en Quarkus para consultar la disponibilidad de citas y conexión con la pantalla de selección en Flutter. | Se requiere finalizar la integración del frontend con el endpoint de disponibilidad para bloquear cupos en tiempo real. | Probar el flujo completo de selección de citas en dispositivo Android y apoyar en la configuración del despliegue en la nube. |
| [HU010](HU010) | **Jenny Pescador** | Ajuste visual del listado de citas con diseño en tarjeta, gradiente azul, pestañas (Próximas/Histórico), modal de detalles y filtro dinámico por usuario. Sincronización del código fuente en GitHub. | Proceso de despliegue de la base de datos PostgreSQL y backend Quarkus en la nube (Cloud/Render) en progreso (no finalizado). | Concluir la configuración del servicio Cloud en Render, conectar la API pública en Flutter y generar/ejecutar la APK en dispositivo móvil Android. |
| [HU012](HU012) | **Liseth Osorio** | Integración de la pantalla de reprogramación en Flutter con el endpoint `PUT /api/citas/{id}` en Quarkus y lógica de liberación de cupo previo. | Pendiente por finalizar las pruebas de ejecución del flujo de reprogramación de citas. | Finalizar las pruebas de ejecución locales del endpoint y la interfaz en Flutter para dejar la historia lista para despliegue. |

---


## Daily 3. Fecha: 26/10/2026 - Hora: 09:10p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU008](HU008) | Wilson Colmenares | Finalización del diseño de las pantallas de selección de fecha y hora en Flutter. Creación de las entidades JPA `Especialidad` y `Medico` junto con sus repositorios en Quarkus. | Se requiere confirmación sobre la regla de negocio para deshabilitar los horarios ya ocupados en la vista del cliente. | Desarrollar el servicio REST en Quarkus para consultar la disponibilidad de citas y conectarlo con la vista de selección en Flutter. |
| [HU010](HU010) | Jenny Pescador | Creación del modelo `Cita`, el servicio HTTP (`CitaService`) y la pantalla `mis_citas_screen.dart` en Flutter. Realización de pruebas de integración de extremo a extremo consumiendo el endpoint `GET /api/citas/usuario/{idUsuario}` de Quarkus.| Se definieron las reglas de ordenamiento en pantalla (citas `PRÓXIMA` primero, seguidas de `ATENDIDA`, `CANCELADA` y `FINALIZADA`). Sin bloqueantes. | Ajustar el diseño visual del listado de citas en Flutter según los estados definidos y realizar pruebas integradas finales del módulo de consulta. |
| [HU012](HU012) | Liseth Osorio | Desarrollo de la pantalla para seleccionar la nueva fecha/hora en Flutter y creación del endpoint `PUT /api/citas/{id}` en Quarkus para la actualización de citas y liberación del cupo anterior. | Pendiente definir el mensaje de error o restricción en pantalla cuando se intente reprogramar con menos de 24 horas de anticipación. | Integrar la pantalla de Flutter con el endpoint `PUT` de Quarkus y agregar las validaciones de cambio de horario en el frontend. |



## Daily 2. Fecha: 19/10/2026 - Hora: 09:45p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU008](HU008) | Wilson Colmenares | Diseño preliminar de las pantallas de selección de especialidad y profesional en Flutter. Inicio del modelado de las entidades `Especialidad` y `Medico` en Quarkus. | Se requiere confirmación de las reglas de negocio sobre la cantidad máxima de citas por día por profesional. | Finalizar las vistas de selección de fecha y hora en Flutter y crear las entidades JPA e interfaces de repositorio en Quarkus. |
| [HU010](HU010) | Jenny Pescador | Creación de la tabla `citas` en PostgreSQL/pgAdmin 4 con datos de prueba. Implementación de la entidad `Cita.java` y del endpoint `GET /api/citas/usuario/{idUsuario}` en Quarkus con pruebas exitosas en navegador/Postman. | Falta definir cómo se agruparán y ordenarán las citas por estado en la interfaz de Flutter. | Crear el modelo `Cita`, el servicio HTTP (`CitaService`) y la pantalla `mis_citas_screen.dart` en Flutter para realizar la integración con el backend. |
| [HU012](HU012) | Liseth Osorio | Diseño del flujo de reprogramación en Flutter y definición del DTO/Entidad para la actualización de fechas en Quarkus.| Pendiente definir si la reprogramación tiene un límite máximo de intentos o de horas de anticipación. | Desarrollar la pantalla de selección de nueva fecha/hora en Flutter y crear el endpoint `PUT` en Quarkus para actualizar la cita y liberar el cupo previo.|


## Daily 1. Fecha: 18/10/2026 - Hora: 09:00 p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU008](HU008) | Wilson Colmenares | Revisión de la historia de usuario de agendamiento de citas médicas y definición del flujo que debe seguir el paciente: selección de especialidad, profesional, fecha y hora disponibles. Identificación de las validaciones necesarias antes de confirmar la cita. | Falta definir cómo se calculará y mostrará la disponibilidad de horarios por profesional. | Diseñar la pantalla inicial de selección de especialidad y profesional en Flutter, y comenzar a modelar en Quarkus las entidades necesarias para la cita. |
| [HU010](HU010) | Jenny Pescador | Revisión de la historia de usuario de consulta de citas y definición de la información que debe mostrarse al paciente: profesional, especialidad, fecha, hora, número y estado de la cita. Análisis de los posibles estados que puede tener una cita (próxima, atendida, cancelada, finalizada). | Falta definir cómo se agruparán y ordenarán las citas por estado en la pantalla. | Diseñar la pantalla de listado de citas del paciente en Flutter y comenzar a modelar en Quarkus la consulta de citas por usuario. |
| [HU012](HU012) | Liseth Osorio | Revisión de la historia de usuario de reprogramación de citas y definición de las condiciones bajo las cuales una cita puede reprogramarse. Identificación de la necesidad de liberar el horario anterior al momento de asignar uno nuevo. | Falta definir qué pasa si el paciente intenta reprogramar una cita que ya fue atendida o cancelada. | Diseñar la pantalla de reprogramación en Flutter y comenzar a modelar en Quarkus la lógica para actualizar fecha y hora de una cita. |