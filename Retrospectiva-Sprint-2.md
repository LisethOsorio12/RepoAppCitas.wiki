# 🔄 Retrospectiva Scrum: Sprint 2

**Fecha:** 28 de Octubre, 2026  
**Facilitador:**  
**Equipo:** Equipo de Desarrollo Citas Médicas (Jenny Pescador, Wilson Colmenares, Liseth Osorio)  
**Proyecto:** App de agendamiento de citas médicas  

---

## 📊 Resumen del Sprint

* **Objetivo del Sprint (Sprint Goal):** Desarrollar la selección y agendamiento de citas médicas (HU008), implementar la consulta completa del historial y detalle de citas del paciente (HU010), e integrar el flujo de reprogramación con liberación de cupos (HU012), conectando el sistema a un entorno en la nube (Cloud/GitHub) y permitiendo su ejecución móvil en Android.
* **Métricas Clave:**
  * **Puntos de historia comprometidos:** 21 PHU
  * **Puntos de historia terminados:** 14 PHU
  * **Velocidad del equipo:** 14 PHU (7 PHU correspondientes a la HU012 pendientes por cierre de pruebas y despliegue final en Cloud).

---

## 🧩 Dinámica de la Retrospectiva

### ⛵ 1. ¿Qué nos impulsó a avanzar?
* **[Cohesión en el Frontend y UX]:** Logramos una interfaz unificada en Flutter con gradiente azul profesional, modales emergentes de detalle, cálculo y formateo preciso de fechas (`DD/MM/YYYY - HH:MM AM/PM`) y selector dinámico de usuario sin errores de compilación.
* **[Integración y Control de Versiones]:** Se consolidó y sincronizó con éxito el repositorio centralizado en GitHub (`restaurante-G4/App-agendamiento-de-citas-medicas`), alineando los proyectos de Quarkus y Flutter.
* **[Cumplimiento de historias clave]:** Se completó el desarrollo funcional y las pruebas e integración del listado y detalle de citas para **HU010** y la selección/disponibilidad para **HU008**.

### ⚓ 2. ¿Qué nos frenó o detuvo?
* **[Despliegue e infraestructura en la Nube - HU010/General]:** La configuración de la base de datos PostgreSQL en la nube (Render) y la migración del backend Quarkus desde GitHub tomó más tiempo del estimado, dejando la conexión remota en proceso al cierre del sprint.
* **[Pruebas de ejecución en lógica compleja - HU012]:** La historia de reprogramación de citas requirió validaciones estrictas de liberación de cupos previos y restricciones de tiempo (24 horas), lo que retrasó la finalización de sus pruebas de ejecución integradas.
* **[Ajustes de modelos y parseo en Flutter]:** Se presentaron errores puntuales de compilación al formatear fechas provenientes de PostgreSQL y en el maquetado de widgets (como errores de argumentos en `Center`), requiriendo refactorización sobre la marcha.

### 🦈 3. ¿Qué peligros o riesgos detectamos?
* **[Dependencia de la API en la Nube para la APK Android]:** Si no se concluye el despliegue del backend en Render, la compilación de la APK móvil no podrá consumir datos reales desde dispositivos celulares fuera de la red local.
* **[Acumulación de PHU no cerradas]:** Dejar las pruebas de ejecución de la HU012 para la fase final del sprint impidió contabilizar sus 7 PHU dentro de la velocidad terminada de este sprint.
* **[Sincronización de esquemas entre Local y Cloud]:** Riesgo de discrepancias entre las tablas de PostgreSQL locales en pgAdmin 4 y la base de datos remota en la nube al insertar registros de prueba.

---

## 💡 Ideas de Mejora (Brainstorming)

* **[Idea 1] ->** Priorizar la configuración del entorno en la nube (Cloud) desde el día 1 del sprint para no dejar la infraestructura como un cuello de botella al final.
* **[Idea 2] ->** Ejecutar pruebas integradas E2E de historias complejas (como la reprogramación HU012) a medida que se entregan los endpoints en Quarkus, evitando acumular validaciones.
* **[Idea 3] ->** Generar compilaciones de prueba (APK en Android) en etapas intermedias del sprint para validar la conectividad del cliente móvil con tiempo.

---

## 🎯 Plan de Acción (Action Items)

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :---: | :--- | :--- | :--- |
| **1** | Finalizar la conexión de PostgreSQL y el despliegue del backend Quarkus en Render desde GitHub | **@JennyPescador** | API pública respondiendo a peticiones HTTP y conectada con la base de datos Cloud. |
| **2** | Culminar la batería de pruebas de ejecución locales e integración de la HU012 (Reprogramación) | **@LisethOsorio** | Endpoint `PUT /api/citas/{id}` validado y libre de errores en la interfaz de Flutter. |
| **3** | Configurar la URL Cloud en Flutter, generar la APK Release y ejecutar en dispositivo móvil Android | **@WilsonColmenares / @JennyPescador** | Aplicación instalada y funcionando en un celular Android físico consumiendo la nube. |

---

## 💬 Preguntas Obligatorias y Conclusiones del Equipo

* **¿Qué hicimos bien?**
  * Diseñamos una arquitectura limpia y profesional en Flutter con soporte dinámico para cambio de usuario, pestañas organizadas (Próximas/Histórico) y modales de detalle.
  * Mantuvimos la sincronización constante del código fuente en el repositorio oficial de GitHub.
  * Resolvimos de forma ágil los bloqueantes de compilación y parseo de fechas en el frontend.

* **¿Qué no hicimos tan bien?**
  * No previmos la complejidad del despliegue en la nube (Render/Cloud), lo que impidió cerrar al 100% el enlace remoto en este sprint.
  * Retrasamos el cierre de las pruebas de ejecución de la **HU012**, impidiendo que sus 7 PHU contaran como terminados dentro de las métricas.

* **¿Qué debemos mantener?**
  * La colaboración estrecha para diagnosticar y corregir errores de código/compilación de inmediato.
  * El compromiso de mantener la calidad visual y de arquitectura en cada módulo desarrollado.

* **¿Qué debemos evitar?**
  * Posponer la infraestructura en la nube y el despliegue para los últimos días del sprint.
  * Iniciar la fase de pruebas integradas de funcionalidades críticas cuando el tiempo de entrega es muy ajustado.

> **Cierre:** *"La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."*