## Daily 2. Fecha: 19/10/2026 - Hora: 09:45p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU008](HU008) | Wilson Colmenares | Diseño preliminar de las pantallas de selección de especialidad y profesional en Flutter. Inicio del modelado de las entidades `Especialidad` y `Medico` en Quarkus.[cite: 4] | Se requiere confirmación de las reglas de negocio sobre la cantidad máxima de citas por día por profesional. | Finalizar las vistas de selección de fecha y hora en Flutter y crear las entidades JPA e interfaces de repositorio en Quarkus. |
| [HU010](HU010) | Jenny Pescador | Creación de la tabla `citas` en PostgreSQL/pgAdmin 4 con datos de prueba. Implementación de la entidad `Cita.java` y del endpoint `GET /api/citas/usuario/{idUsuario}` en Quarkus con pruebas exitosas en navegador/Postman.[cite: 4] | Falta definir cómo se agruparán y ordenarán las citas por estado en la interfaz de Flutter.[cite: 4] | Crear el modelo `Cita`, el servicio HTTP (`CitaService`) y la pantalla `mis_citas_screen.dart` en Flutter para realizar la integración con el backend.[cite: 4] |
| [HU012](HU012) | Liseth Osorio | Diseño del flujo de reprogramación en Flutter y definición del DTO/Entidad para la actualización de fechas en Quarkus.[cite: 4] | Pendiente definir si la reprogramación tiene un límite máximo de intentos o de horas de anticipación. | Desarrollar la pantalla de selección de nueva fecha/hora en Flutter y crear el endpoint `PUT` en Quarkus para actualizar la cita y liberar el cupo previo.[cite: 4] |


## Daily 1. Fecha: 18/10/2026 - Hora: 09:00 p.m.

**Invitados** -

**Asistentes - Jenny Pescador / Wilson Colmenares / Liseth Osorio**

| HU | Development | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU008](HU008) | Wilson Colmenares | Revisión de la historia de usuario de agendamiento de citas médicas y definición del flujo que debe seguir el paciente: selección de especialidad, profesional, fecha y hora disponibles. Identificación de las validaciones necesarias antes de confirmar la cita. | Falta definir cómo se calculará y mostrará la disponibilidad de horarios por profesional. | Diseñar la pantalla inicial de selección de especialidad y profesional en Flutter, y comenzar a modelar en Quarkus las entidades necesarias para la cita. |
| [HU010](HU010) | Jenny Pescador | Revisión de la historia de usuario de consulta de citas y definición de la información que debe mostrarse al paciente: profesional, especialidad, fecha, hora, número y estado de la cita. Análisis de los posibles estados que puede tener una cita (próxima, atendida, cancelada, finalizada). | Falta definir cómo se agruparán y ordenarán las citas por estado en la pantalla. | Diseñar la pantalla de listado de citas del paciente en Flutter y comenzar a modelar en Quarkus la consulta de citas por usuario. |
| [HU012](HU012) | Liseth Osorio | Revisión de la historia de usuario de reprogramación de citas y definición de las condiciones bajo las cuales una cita puede reprogramarse. Identificación de la necesidad de liberar el horario anterior al momento de asignar uno nuevo. | Falta definir qué pasa si el paciente intenta reprogramar una cita que ya fue atendida o cancelada. | Diseñar la pantalla de reprogramación en Flutter y comenzar a modelar en Quarkus la lógica para actualizar fecha y hora de una cita. |