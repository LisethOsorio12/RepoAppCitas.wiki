🔄 Retrospectiva Scrum: Sprint 2

**Fecha:** 28 de Octubre, 2026  
**Facilitador:** Jenny Pescador  
**Equipo:** Equipo de Desarrollo Citas Médicas (Jenny Pescador, Wilson Colmenares, Liseth Osorio)  
**Proyecto:** App de agendamiento de citas médicas  

---

### 📊 Resumen del Sprint
* **Objetivo del Sprint (Sprint Goal):** Desarrollar la experiencia completa del agendamiento de citas médicas, permitiendo al paciente seleccionar disponibilidad (HU008), consultar sus citas próximas e historial (HU010) y gestionar la reprogramación de horarios (HU012).
* **Métricas Clave:**
  * Puntos de historia comprometidos: 21 PHU
  * Puntos de historia terminados: 21 PHU
  * Velocidad del equipo: 21 PHU

---

### 🧩 Dinámica de la Retrospectiva

#### ⛵ 1. ¿Qué nos impulsó a avanzar?
* **[Cohesión en el Frontend y UX]:** Se logró un diseño limpio y profesional en Flutter con gradientes azules, ventanas modales de detalle, cálculo preciso de fechas en formato `DD/MM/YYYY - HH:MM AM/PM` y selector dinámico de usuario sin errores de compilación.
* **[Sincronización en GitHub]:** La centralización y organización de la base de código unificada en GitHub (`restaurante-G4/App-agendamiento-de-citas-medicas`) permitió trabajar sobre los mismos modelos de entidad y endpoints en Quarkus sin sobreescribir funcionalidades entre las historias HU008, HU010 y HU012.
* **[Evolución de la Lógica de Negocio]:** Se implementó correctamente la separación de pestañas en Flutter (*Próximas* vs *Histórico*) y el filtrado por estados (`PROGRAMADA`, `ATENDIDA`, `CANCELADA`, `FINALIZADA`).

---

#### ⚓ 2. ¿Qué nos frenó o detuvo?
* **[Configuración e Integración Cloud/Render - HU010]:** La transición del backend de Quarkus y la base de datos PostgreSQL desde el entorno local (`localhost` / `pgAdmin 4`) hacia la nube (Cloud/Render) tomó más tiempo del esperado por ajustes en la conexión remota JDBC y variables de entorno.
* **[Formato de Fechas e Incompatibilidades en Flutter - HU010]:** Se presentaron inconvenientes en el parseo del formato de fechas traídas desde PostgreSQL (`TIMESTAMP`) al frontend de Flutter, requiriendo refactorizaciones en el `cita_model.dart` y limpieza de caché mediante *Hot Restart*.
* **[Validación Compleja en Reprogramación de Citas - HU012]:** La lógica para liberar cupos previos y validar reglas de restricción de tiempo en la reprogramación (`PUT /api/citas/{id}`) requirió más iteraciones de prueba de las estimadas originalmente.

---

#### 🦈 3. ¿Qué peligros o riesgos detectamos?
* **[Dependencia de Entornos Locales hasta el Cierre]:** Mantener las pruebas de la API en `localhost` hasta la fase final del sprint generó cuellos de botella para el despliegue en la nube y la posterior generación/ejecución de la APK en un dispositivo Android.
* **[Cierre Apretado de Pruebas Integradas]:** Acumular las pruebas de ejecución e integración de flujos complejos (como la liberación de cupos en HU012) cerca de la fecha límite del sprint pone en riesgo el cumplimiento del *Definition of Done* (DoD).
* **[Variaciones en Estructuras de Base de Datos entre Entornos]:** Diferencias entre la base de datos local y la de producción en la nube pueden generar errores imprevistos en los endpoints REST si los scripts SQL no se ejecutan de manera sincronizada.

---

### 💡 Ideas de Mejora (Brainstorming)
* **[Idea 1] ->** Configurar y validar el entorno de base de datos en la nube (Cloud/Render) desde los primeros días del Sprint 3 para evitar despliegues de último minuto.
* **[Idea 2] ->** Implementar una suite de pruebas automatizadas o colecciones de Postman compartidas para validar endpoints de Quarkus tan pronto como se construyan.
* **[Idea 3] ->** Generar las compilaciones de APK para Android de manera continua durante el sprint para validar el comportamiento visual y de red directamente en hardware móvil real.

---

### 🎯 Plan de Acción (Action Items)

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :--- | :--- | :--- | :--- |
| **1** | Finalizar la conexión de la base de datos PostgreSQL y despliegue del backend en Render enlazado a GitHub. | @JennyPescador | URL pública del servidor web activa e integrada con la base de datos en la nube. |
| **2** | Completar el ciclo de pruebas de ejecución de la historia de reprogramación de citas (HU012) e integración con el frontend. | @LisethOsorio | Pruebas de integración del endpoint `PUT` validadas al 100% sin bloqueos. |
| **3** | Configurar las variables de entorno en Flutter para apuntar al servidor Cloud y generar el instalador APK en dispositivo Android. | @WilsonColmenares | Aplicación compilada en APK ejecutándose correctamente en dispositivo móvil físico. |

---

### 💬 Preguntas Obligatorias y Conclusiones del Equipo

* **¿Qué hicimos bien?**
  * Logramos completar el desarrollo técnico de las historias de usuario del Sprint 2 (**HU008**, **HU010** y **HU012**) sumando un total de **21 PHU**.
  * Mantuvimos una excelente calidad de interfaz de usuario (UI/UX) con tarjetas dinámicas, pestañas de categorías y ventanas emergentes de detalle.
  * Mantuvimos el repositorio de GitHub actualizado y sincronizado en todo momento.

* **¿Qué no hicimos tan bien?**
  * Dejamos la configuración y conexión con la infraestructura Cloud (Render y PostgreSQL remoto) para la fase final del sprint.
  * Nos extendimos en el tiempo previsto para las pruebas de ejecución de la reprogramación de citas (**HU012**).

* **¿Qué debemos mantener?**
  * La comunicación abierta y fluida entre Jenny, Wilson y Liseth para destrabar problemas técnicos de código.
  * El estándar visual y arquitectónico alcanzado en la combinación de Quarkus y Flutter.

* **¿Qué debemos evitar?**
  * Postergar la prueba de los endpoints en servidores públicos (Cloud) confiando únicamente en la ejecución local (`localhost`).
  * Acumular la ejecución de pruebas del flujo completo para las últimas horas del sprint.

---

> **Cierre:** *"La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."*