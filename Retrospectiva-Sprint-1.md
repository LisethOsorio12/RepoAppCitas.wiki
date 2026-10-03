# 🔄 Retrospectiva Scrum - Sprint 1

* **Fecha:** 03 de Octubre, 2026
* **Facilitador:** [Nombre del Facilitador]
* **Equipo:** [Nombre del Equipo]
* **Proyecto:** Plataforma de Gestión Médica / Salud

---

## 📊 Resumen del Sprint

* **Objetivo del Sprint (Sprint Goal):** Implementar las funcionalidades base de autenticación de usuarios y la consulta inicial del catálogo de especialidades médicas.
* **Métricas Clave:**
  * **Puntos de historia comprometidos:** 11 PHU
  * **Puntos de historia terminados:** 11 PHU
  * **Velocidad del equipo:** 11 PHU

### 📋 Historias de Usuario Trabajadas (Sprint Backlog 1)

| Código | Historia de Usuario | PHU | Estado |
| :--- | :--- | :---: | :---: |
| **HU001** | Registro de usuario | 5 | Finalizado |
| **HU002** | Inicio de sesión | 3 | Finalizado |
| **HU006** | Consulta de especialidades médicas | 3 | Finalizado |
| **Total** | | **11** | **100% Completado** |

---

## 🧩 Dinámica de la Retrospectiva: El Barco Velero (Sailboat)

### ⛵ 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
* **Cumplimiento del Backlog:** Se completaron las 3 historias de usuario planificadas (HU001, HU002 y HU006), logrando entregar los 11 PHU comprometidos.
* **Bases Técnicas Sólidas:** Se estructuraron adecuadamente los módulos de onboarding y seguridad que servirán de base para los siguientes módulos del sistema médico.

### ⚓ 2. ¿Qué nos frenó o detuvo? (Anclas)
* **Pruebas Manuales Extensas:** Alto tiempo invertido en la validación manual de flujos de registro e inicio de sesión.
* **Falta de Claridad en Criterios de Aceptación:** Dudas puntuales durante el desarrollo sobre el *Definition of Done* (DoD) de las historias de usuario.

### 🦈 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
* **Silos de Conocimiento (Bus Factor):** Dependencia de una sola persona para la configuración de entornos y reglas del dominio médico.
* **Cuello de Botella en QA:** Si aumenta la carga de historias en los próximos sprints, las pruebas manuales ralentizarán la entrega.

---

## ❓ Preguntas de Evaluación Obligatorias

### 🟢 ¿Qué hicimos bien?
1. Entregar el 100% de los Puntos de Historia comprometidos en el Sprint 1 (HU001, HU002 y HU006).
2. Priorizar el valor de negocio inicial integrando el acceso seguro y la consulta del catálogo de especialidades médicas.
3. Mantener una estimación acertada de la capacidad del equipo (11 PHU).

### 🔴 ¿Qué no hicimos tan bien?
1. Depender en exceso de pruebas manuales para validar los flujos de autenticación.
2. Iniciar la ejecución de algunas historias con criterios de aceptación o *Definition of Done* poco visibles.
3. No distribuir de forma equitativa el conocimiento del entorno de desarrollo entre todo el equipo.

### 🔵 ¿Qué debemos mantener?
1. El enfoque claro en los objetivos centrales del Sprint (*Sprint Goal*).
2. El ritmo de estimación realista aplicado al Sprint Backlog.
3. La colaboración abierta y comunicación constante entre el equipo de desarrollo y el Product Owner.

### ⚠️ ¿Qué debemos evitar?
1. Arrancar el desarrollo de historias sin tener el *Definition of Done* (DoD) formalmente acordado.
2. Postergar la automatización de pruebas para etapas avanzadas del proyecto.
3. Permitir concentrar el conocimiento técnico o de negocio en un solo integrante.

---

## 🎯 Plan de Acción (Action Items)

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :-: | :--- | :--- | :--- |
| **1** | Automatizar las pruebas del módulo de login y registro. | `@DesarrolladorA` | Reducir el tiempo de QA en un 50% para flujos de autenticación. |
| **2** | Definir el *Definition of Done* (DoD) antes del Planning. | `@ProductOwner` | Lista de criterios visible y validada en el tablero de Jira. |

---

## 💬 Conclusiones del Equipo

> *"La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."*