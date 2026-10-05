

# 🔄 Retrospectiva Scrum: Sprint 1

**Fecha:** 03 de Octubre, 2026  
**Facilitador:**  
**Equipo:** Equipo de Desarrollo Citas Médicas (Jenny Pescador, Wilson Colmenares, Liseth Osorio)  
**Proyecto:** App de agendamiento de citas médicas  

---

## 📊 Resumen del Sprint

* **Objetivo del Sprint (Sprint Goal):** Desarrollar la autenticación básica de usuarios (registro e inicio de sesión) y permitir la visualización inicial de las especialidades médicas disponibles en la aplicación.
* **Métricas Clave:**
  * **Puntos de historia comprometidos:** 11 PHU
  * **Puntos de historia terminados:** 11 PHU
  * **Velocidad del equipo:** 11 PHU

---

## 🧩 Dinámica de la Retrospectiva

### ⛵ 1. ¿Qué nos impulsó a avanzar?
* **[Trabajo en equipo y colaboración]:** Logramos completar las 11 PHU planteadas para el Sprint 1 (HU001, HU002 y HU006) apoyándonos mutuamente cuando alguno tenía dudas con el código.
* **[Comunicación constante]:** El uso de herramientas de mensajería y la aclaración rápida de los criterios de aceptación nos permitieron avanzar fluido en las historias de registro y login.

### ⚓ 2. ¿Qué nos frenó o detuvo?
* **[Curva de aprendizaje / Entorno]:** Al inicio perdimos algo de tiempo configurando el entorno local de desarrollo y sincronizando el repositorio del proyecto.
* **[Integración de la base de datos]:** Se nos complicó un poco conectar correctamente las validaciones del usuario en la HU001 (Registro) con la base de datos.
* **[Conflictos de versiones y configuración del entorno - HU002]:** Durante la implementación del inicio de sesión, tuve varios inconvenientes en la configuración inicial: conflictos entre distintas versiones de Java instaladas en el equipo que impedían compilar el proyecto en Quarkus, y errores por carpetas duplicadas al descomprimir el proyecto base, lo que retrasó el arranque del backend.
* **[Políticas de CORS entre Flutter y Quarkus - HU002]:** Al conectar la pantalla de inicio de sesión con el backend, las peticiones eran bloqueadas por el navegador debido a las políticas de seguridad CORS, aunque el servidor funcionaba correctamente al probarlo de forma aislada. Tuve que diagnosticar el problema a fondo (revisando la consola del navegador y probando el backend con comandos directos) hasta implementar un filtro de CORS a nivel de código para solucionarlo.

### 🦈 3. ¿Qué peligros o riesgos detectamos?
* **[Pruebas a última hora]:** Dejar las pruebas del módulo de inicio de sesión y consulta de especialidades para el final del sprint casi frena la entrega a tiempo.
* **[Falta de estandarización en el código]:** Como cada uno programó su parte, notamos diferencias en el estilo del código que pueden dificultar el desarrollo de los siguientes sprints.
* **[Dependencia de la configuración del entorno individual]:** Al no tener una guía compartida de instalación (versiones de Java, base de datos, variables de entorno), cada integrante enfrentó problemas distintos para dejar su entorno funcional, lo que pudo haberse evitado con una checklist común desde el inicio del sprint.

---

## 💡 Ideas de Mejora (Brainstorming)

* **[Idea 1]** -> Crear una pequeña guía de estándares de código o linters para asegurarnos de que todo el proyecto quede uniforme.
* **[Idea 2]** -> Hacer pruebas continuas a medida que terminemos cada HU en lugar de acumularlas al final del sprint.
* **[Idea 3]** -> Documentar una guía de configuración de entorno (versión de Java, dependencias, pasos de instalación de la base de datos) para que todo el equipo use exactamente la misma base y se eviten retrasos por configuración individual.

---

## 🎯 Plan de Acción (Action Items)

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| **1** | Realizar pruebas unitarias e integración en paralelo a medida que se programe cada HU | @WilsonColmenares / @LisethOsorio | Reducir incidencias en QA y entregar antes del cierre del sprint |
| **2** | Definir los DoD (Definition of Done) antes del Planning y acordar el formato de código | @JennyPescador | Lista visible en el tablero de Jira y guía de código compartida |
| **3** | Documentar la configuración de CORS y las versiones de herramientas usadas (Java, Flutter, Postgres) en un README del repositorio | @WilsonColmenares | README actualizado y validado por el equipo antes del Sprint 2 |

---

## 💬 Preguntas Obligatorias y Conclusiones del Equipo

* **¿Qué hicimos bien?**
  * Cumplimos con el 100% de los Puntos de Historia de Usuario asignados al Sprint 1 (HU001, HU002 y HU006).
  * Mantuvimos buena disposición para ayudarnos entre los tres (Jenny, Wilson y Liseth) cuando alguien se trababa con alguna funcionalidad.
  * Definimos adecuadamente el alcance inicial del agendamiento de citas médicas sin sobrecargarnos.
  * A pesar de los obstáculos técnicos de configuración y conexión (versiones de Java, CORS), se logró resolver cada problema de forma metódica hasta dejar el flujo de inicio de sesión funcionando de principio a fin.

* **¿Qué no hicimos tan bien?**
  * Nos faltó organizar mejor los tiempos de entrega individual, dejando la integración final del login y la consulta de especialidades muy justa al cierre del sprint.
  * No definimos reglas claras de revisión de código (pull requests) antes de subir los cambios al repositorio principal.
  * No contamos con una guía común de configuración de entorno, lo que generó que cada integrante perdiera tiempo resolviendo problemas de instalación por su cuenta.

* **¿Qué debemos mantener?**
  * La buena comunicación interna y las ganas de resolver los problemas rápido en equipo.
  * Mantener el compromiso de cumplir con el objetivo trazado para cada sprint.

* **¿Qué debemos evitar?**
  * Procrastinar las tareas de integración o dejar las pruebas para el último día del sprint.
  * Asumir cosas sobre los requerimientos sin consultarle antes al equipo o al facilitador.

**Cierre:** *"La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."*