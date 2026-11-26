# 🔄 Retrospectiva Scrum: Sprint 2

| Campo | Detalle |
|---|---|
| **Proyecto** | MediAgenda – App de agendamiento de citas médicas |
| **Sprint** | Sprint 2 |
| **Fecha de retrospectiva** | 28 de octubre de 2026 |
| **Fecha de actualización (cierre del proyecto)** | 25 de noviembre de 2026 |
| **Facilitador** | |
| **Equipo** | Wilson Steven Colmenares Franco, Liseth Katherine Osorio Parra, Jenny Teresa Pescador Bañol |
| **Estado del Sprint** | ✅ **Finalizado – 100 % de lo comprometido entregado y desplegado en la nube** |

---

## 📊 Resumen del Sprint

* **Objetivo del Sprint (Sprint Goal):** Permitir que el paciente agende, consulte y reprograme sus citas médicas, y dejar la aplicación desplegada en la nube e instalable en el celular.
* **Historias comprometidas:**
  1. **[HU008](HU008)** – Agendar una cita eligiendo especialidad, profesional, fecha y hora disponibles.
  2. **[HU010](HU010)** – Consultar las citas próximas y el historial (atendidas, canceladas y finalizadas), con el detalle de cada una.
  3. **[HU012](HU012)** – Reprogramar una cita, verificando el nuevo horario y liberando el anterior.
  4. **Infraestructura** – Desplegar la aplicación en la nube con base de datos administrada y acceso desde el celular.
* **Resultado:** ✅ Se cumplieron los cuatro objetivos.

### Solución entregada

| Componente | Tecnología |
|---|---|
| Backend y API REST | Java 17 + Spring Boot 3 (seguridad por roles con JWT) |
| Aplicación móvil | PWA (HTML, CSS y JavaScript) instalable en Android (Chrome) e iPhone (Safari) |
| Base de datos | Google Cloud SQL – MySQL 8 (H2 en memoria para desarrollo local) |
| Despliegue | Google Cloud Run con contenedor Docker |
| Integración continua | Cloud Build: cada `push` a `main` en GitHub construye y despliega la app |

### Métricas clave

| Historia de Usuario | Responsable | PHU | Estado |
|---|---|:---:|:---:|
| [HU008](HU008) – Agendamiento de cita médica | Wilson Colmenares | 8 | ✅ Terminada |
| [HU010](HU010) – Consulta de mis citas | Jenny Pescador | 5 | ✅ Terminada |
| [HU012](HU012) – Reprogramación de cita | Liseth Osorio | 8 | ✅ Terminada |
| **Total** | | **21** | **21 / 21** |

| Indicador | Valor |
|---|---|
| Puntos de historia comprometidos | 21 PHU |
| Puntos de historia terminados | 21 PHU |
| Velocidad del equipo | 21 PHU |
| Cumplimiento | 100 % |
| Evolución de la velocidad (Sprint 1 → Sprint 2) | 11 PHU → 21 PHU (**+91 %**) |

> 📝 **Nota de seguimiento:** Al corte de la retrospectiva (28/10/2026) había 13 PHU terminados (HU008 + HU010). HU012 estaba pendiente de pruebas y el despliegue en la nube seguía en progreso. Después de la retrospectiva se ejecutaron las acciones de mejora, HU012 quedó terminada y la aplicación quedó desplegada en Google Cloud, completando los 21 PHU comprometidos.

---

## ✔️ Verificación de criterios de aceptación

### HU008 – Agendamiento de cita médica

| Criterio | Cómo se cumple | Estado |
|---|---|:---:|
| Seleccionar una especialidad | Paso 1 del asistente de agendamiento (`#/agendar`) | ✅ |
| Seleccionar un profesional | Paso 2: solo profesionales activos de la especialidad elegida | ✅ |
| Seleccionar una fecha disponible | Paso 3: el calendario solo muestra los días con cupo | ✅ |
| Seleccionar una hora disponible | Paso 4: las horas ocupadas aparecen tachadas | ✅ |
| Verificar de nuevo la disponibilidad antes de confirmar | El servidor revalida el horario al guardar (`POST /api/citas`) | ✅ |
| El paciente no tiene otra cita en el mismo horario | Validación en el servidor más restricciones únicas en la BD | ✅ |
| Registrar la cita | La cita se guarda con número `MA-000xxx` | ✅ |
| El horario seleccionado queda ocupado | La franja deja de aparecer como disponible | ✅ |
| Mostrar los datos de la cita al registrarla | Se muestra el comprobante con los datos de la cita | ✅ |

### HU010 – Consulta de mis citas

| Criterio | Cómo se cumple | Estado |
|---|---|:---:|
| Consultar sus citas | `GET /api/citas` (el paciente se identifica con su token) | ✅ |
| Mostrar las citas próximas | Pestaña **Próximas** | ✅ |
| Mostrar citas atendidas, canceladas y finalizadas | Pestaña **Historial** con filtros por estado | ✅ |
| Mostrar profesional, especialidad, fecha y hora | Tarjeta de cada cita | ✅ |
| Mostrar el número y el estado de la cita | Número `MA-000xxx` y etiqueta de estado | ✅ |
| Consultar el detalle de una cita | Hoja de detalle al tocar la cita (`GET /api/citas/{id}`) | ✅ |

### HU012 – Reprogramación de cita

| Criterio | Cómo se cumple | Estado |
|---|---|:---:|
| La cita permite reprogramación | Solo citas *programadas*, con al menos **2 horas** de anticipación y máximo **3** reprogramaciones | ✅ |
| Mostrar nuevas fechas disponibles | Calendario con los días con cupo del mismo profesional | ✅ |
| Mostrar nuevos horarios disponibles | Grilla de horas libres | ✅ |
| Verificar que el nuevo horario esté disponible | Validación en el servidor (`PUT /api/citas/{id}/reprogramar`) | ✅ |
| Actualizar la fecha y la hora de la cita | Se guardan la nueva fecha y hora | ✅ |
| Liberar el horario anterior | El cupo anterior queda libre para otros pacientes | ✅ |
| Mostrar los nuevos datos de la cita | Pantalla de confirmación con el **antes** y el **después** | ✅ |

---

## 🧩 Dinámica de la Retrospectiva

### ⛵ 1. ¿Qué nos impulsó a avanzar?
* **[Entregas tempranas]:** HU008 y HU010 quedaron funcionales desde el primer corte del sprint.
* **[Reglas de negocio claras]:** Las dudas que surgieron en los Daily's (horarios ocupados, ordenamiento por estado, límites para reprogramar) se resolvieron en equipo y quedaron implementadas en el servidor.
* **[Lecciones del Sprint 1 aplicadas]:** Criterios de aceptación claros, una guía de instalación (README) y menos problemas de configuración del entorno: en local la app corre con H2 sin instalar base de datos.
* **[Trabajo en equipo]:** El repositorio se mantuvo sincronizado en GitHub y los errores se corrigieron rápido porque nos apoyamos entre los tres.

### ⚓ 2. ¿Qué nos frenó o detuvo?
* **[Despliegue en la nube sin planear desde el inicio]:** No previmos con tiempo la infraestructura en la nube, así que el despliegue tomó más de lo estimado y obligó a ajustar la arquitectura al final del sprint.
* **[Pruebas al final – HU012]:** Igual que en el Sprint 1, las pruebas de la reprogramación se dejaron para el cierre y retrasaron la entrega de la historia.
* **[Diferencias entre el entorno local y la nube]:** La base de datos local y la de la nube no coincidían, lo que generó errores al desplegar.
* **[Errores en el manejo de fechas y horas]:** Tuvimos errores de formato y de zona horaria entre el backend y la interfaz.

### 🦈 3. ¿Qué peligros o riesgos detectamos? (estado final)

| Riesgo | Estado final |
|---|---|
| La app en el celular sin conexión al backend mientras la nube no estuviera lista | ✅ Mitigado: la app se instala desde la URL pública de Cloud Run |
| PHU de HU012 sin contabilizar por pruebas tardías | ✅ Mitigado: la historia quedó terminada y contabilizada |
| Diferencias entre la base local y la de la nube | ✅ Mitigado: Hibernate crea las tablas y carga los datos iniciales en ambos entornos |
| Dobles reservas si dos pacientes confirman al mismo tiempo | ✅ Mitigado: restricciones únicas en la base de datos |
| No hay pruebas automatizadas en el repositorio | ⚠️ Abierto: las pruebas fueron manuales y quedan como mejora |

---

## 🚧 Impedimentos encontrados y cómo se resolvieron

| Impedimento | Solución aplicada | Estado |
|---|---|:---:|
| Despliegue en la nube más lento de lo esperado | Se empaquetó la app con Docker y se desplegó en Google Cloud Run, conectada a Google Cloud SQL (MySQL 8) | ✅ Resuelto |
| Despliegues manuales repetitivos | Se configuró Cloud Build para desplegar automáticamente en cada `push` a `main` | ✅ Resuelto |
| HU012: liberar el horario anterior y validar las reglas de reprogramación | Se implementaron las validaciones en el servidor y se probaron de punta a punta | ✅ Resuelto |
| Errores de fechas y zona horaria | Se fijó la zona horaria `America/Bogota` en el servidor y se estandarizó el formato de fechas | ✅ Resuelto |
| Instalar la app en el celular | La app se publicó como PWA (HTTPS en Cloud Run) instalable en Android e iPhone | ✅ Resuelto |

---

## 💡 Ideas de Mejora (Lecciones aprendidas)

* **[Idea 1]** -> Definir y configurar la infraestructura en la nube desde el **día 1** del sprint, no al final.
* **[Idea 2]** -> Hacer pruebas E2E a medida que se termina cada endpoint, en lugar de acumularlas al cierre.
* **[Idea 3]** -> Agregar pruebas automatizadas (unitarias y de integración) para las reglas de agendamiento y reprogramación.
* **[Idea 4]** -> Desplegar versiones de prueba a mitad del sprint para detectar antes los problemas de integración.

---

## 🎯 Plan de Acción (Action Items) y seguimiento

| # | Acción concreta | Responsable (Owner) | Criterio de aceptación / éxito | Estado |
|:---:|---|---|---|:---:|
| **1** | Terminar el despliegue en Google Cloud (Cloud Run + Cloud SQL) con despliegue automático desde GitHub | @JennyPescador | URL pública funcionando y conectada a la base de datos en la nube | ✅ Cumplida |
| **2** | Terminar las pruebas de HU012 y validar `PUT /api/citas/{id}/reprogramar` | @LisethOsorio | La reprogramación libera el horario anterior y respeta las reglas (2 h de anticipación, máximo 3 veces) | ✅ Cumplida |
| **3** | Instalar la app en un celular desde la URL de la nube y probar el flujo completo | @WilsonColmenares / @JennyPescador | Desde el celular se puede agendar, consultar y reprogramar contra la nube | ✅ Cumplida |

---

## 💬 Preguntas Obligatorias y Conclusiones del Equipo

* **¿Qué hicimos bien?**
  * Cumplimos el 100 % de los PHU del Sprint 2 (HU008, HU010 y HU012) y todos sus criterios de aceptación.
  * Casi duplicamos la velocidad del equipo respecto al Sprint 1.
  * Dejamos la aplicación **desplegada en Google Cloud** con despliegue automático e instalable en el celular.
  * Cerramos todas las acciones de mejora acordadas en esta retrospectiva.

* **¿Qué no hicimos tan bien?**
  * No planeamos la infraestructura en la nube desde el inicio, lo que obligó a hacer ajustes al final del sprint.
  * Volvimos a dejar parte de las pruebas (HU012) para el final, un punto que ya habíamos identificado en el Sprint 1.
  * No dejamos pruebas automatizadas en el repositorio.

* **¿Qué debemos mantener?**
  * La comunicación constante y el apoyo entre los tres integrantes.
  * El compromiso de cumplir el 100 % del objetivo de cada sprint.
  * Validar las reglas de negocio en el servidor y no solo en la interfaz.

* **¿Qué debemos evitar?**
  * Dejar la infraestructura y las pruebas para los últimos días del sprint.
  * Cambiar decisiones técnicas tarde sin dejarlas documentadas en la wiki.

---

## 🏁 Conclusión del proyecto

El equipo finalizó **MediAgenda** con los dos sprints completos:

| Sprint | Alcance | PHU comprometidos | PHU completados | Cumplimiento |
|---|---|:---:|:---:|:---:|
| Sprint 1 | Registro, inicio de sesión y especialidades | 11 | 11 | 100 % |
| Sprint 2 | Agendar, consultar y reprogramar citas + despliegue en la nube | 21 | 21 | 100 % |
| **Total del proyecto** | | **32** | **32** | **100 %** |

La aplicación quedó **desplegada en Google Cloud** (Spring Boot en Cloud Run + MySQL en Cloud SQL) y se instala como app en Android e iPhone. El paciente puede registrarse, iniciar sesión, consultar especialidades, agendar citas, ver sus próximas citas y su historial, y reprogramar citas. La velocidad del equipo pasó de 11 a 21 PHU entre sprints. Las lecciones aprendidas, sobre todo anticipar la infraestructura y probar de forma continua, quedan como base para proyectos futuros.

**Cierre:** *"La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."*