# 🔄 Retrospectiva Scrum: Sprint 2

**Fecha:** 25 de noviembre, 2026  
**Facilitador:**  
**Equipo:** Equipo de Desarrollo Citas Médicas (Jenny Pescador, Wilson Colmenares, Liseth Osorio)  
**Proyecto:** App de agendamiento de citas médicas  

---

# 🔁 Retrospectiva Sprint 2 – MediAgenda

| Campo | Detalle |
|---|---|
| **Proyecto** | MediAgenda – App de agendamiento de citas médicas |
| **Sprint** | Sprint 2 |
| **Fecha de retrospectiva** | 28 de octubre de 2026 |
| **Fecha de actualización (cierre)** | 25 de noviembre de 2026 |
| **Facilitador** | Jenny Teresa Pescador Bañol |
| **Participantes** | Wilson Steven Colmenares Franco, Liseth Katherine Osorio Parra, Jenny Teresa Pescador Bañol |
| **Estado del Sprint** | ✅ **Finalizado – 100 % de lo comprometido entregado** |

---

## 🎯 Objetivo del Sprint

1. **HU008:** Seleccionar y agendar citas médicas según la disponibilidad de los profesionales.
2. **HU010:** Consultar el historial completo de mis citas y ver el detalle de cada una.
3. **HU012:** Reprogramar una cita, liberando el horario anterior y respetando la regla de 24 horas.
4. Conectar la app a la nube (PostgreSQL + Quarkus en Render) y ejecutarla en un dispositivo Android físico.

**Resultado:** ✅ Se cumplieron los cuatro objetivos.

---

## 📊 Métricas del Sprint

| Historia de Usuario | Responsable | PHU | Estado |
|---|---|:---:|:---:|
| HU008 – Agendamiento de cita médica | Wilson Colmenares | 8 | ✅ Terminada |
| HU010 – Consulta de mis citas | Jenny Pescador | 5 | ✅ Terminada |
| HU012 – Reprogramación de cita | Liseth Osorio | 8 | ✅ Terminada |
| **Total** | | **21** | **21 / 21** |

| Indicador | Valor |
|---|---|
| PHU comprometidos | 21 |
| PHU completados | 21 |
| Velocidad del Sprint | 21 PHU |
| Cumplimiento | 100 % |
| Velocidad Sprint 1 → Sprint 2 | 11 PHU → 21 PHU (+91 %) |

> 📝 **Nota de seguimiento:** Al corte de la retrospectiva (28/10/2026) había 13 PHU terminados (HU008 + HU010). HU012 estaba pendiente de pruebas y el despliegue en la nube seguía en progreso. Después de la retrospectiva se ejecutaron las acciones de mejora, HU012 quedó terminada y la aplicación quedó desplegada en la nube, completando los 21 PHU comprometidos.
---

## ✅ ¿Qué salió bien?

- Interfaz unificada en Flutter: degradado azul, modales de detalle, fechas en formato `DD/MM/AAAA - HH:MM AM/PM` y selector de usuario.
- HU008 y HU010 quedaron funcionales desde el primer corte.
- HU012 terminada: el endpoint `PUT /api/citas/{id}` está validado, libera el horario anterior y aplica la regla de 24 horas.
- Despliegue en la nube terminado: PostgreSQL y el backend Quarkus quedaron en Render, conectados desde GitHub.
- APK de release generado y probado en un celular Android físico, consumiendo la API pública.
- Repositorio sincronizado y buena colaboración del equipo: los errores se corrigieron rápido y nos ayudamos entre todos.
- Aplicamos las lecciones del Sprint 1: guía de versiones, manejo de CORS y criterios de aceptación claros.

## ❌ ¿Qué salió mal?

- No previmos a tiempo el despliegue en la nube, así que la configuración de Render tomó más de lo planeado.
- Las pruebas de HU012 se dejaron para el final, igual que en el Sprint 1, y retrasaron el cierre de la historia.
- Hubo diferencias de esquema entre la base local (pgAdmin) y la base en la nube que tocó sincronizar a mano.
- Tuvimos errores de compilación de widgets y de parseo de fechas en Flutter.

## 🚧 Impedimentos encontrados y cómo se resolvieron

| Impedimento | Solución aplicada | Estado |
|---|---|:---:|
| Despliegue de PostgreSQL y Quarkus en Render más lento de lo esperado | Se configuró el despliegue desde GitHub y la API pública se conectó a la base en la nube | ✅ Resuelto |
| HU012: liberar horarios y validar la regla de 24 h | Se implementaron las validaciones en el backend y se probaron de punta a punta | ✅ Resuelto |
| Errores de parseo de fechas y de compilación en Flutter | Se estandarizó el formato de fechas y se corrigieron los widgets | ✅ Resuelto |
| El APK no llegaba al backend local | Se configuró la URL de la nube en Flutter y se generó el APK de release | ✅ Resuelto |
| Esquema distinto entre la base local y la base en la nube | Se unificó el script de base de datos | ✅ Resuelto |

## ⚠️ Riesgos identificados (estado final)

| Riesgo | Estado final |
|---|---|
| El APK sin conexión al backend mientras Render no estuviera listo | ✅ Mitigado: la app funciona contra la nube |
| PHU de HU012 sin contabilizar por pruebas tardías | ✅ Mitigado: la historia quedó terminada y contabilizada |
| Diferencias de esquema entre la base local y la de la nube | ✅ Mitigado: el script quedó unificado |

## 💡 Ideas de mejora (lecciones aprendidas)

- Configurar la infraestructura en la nube desde el **día 1** del sprint.
- Hacer pruebas E2E a medida que se terminan los endpoints, no al final.
- Generar APKs de prueba a mitad del sprint para detectar antes los problemas de integración.
- Mantener un solo script de base de datos versionado en el repositorio.

---

## 📌 Seguimiento de acciones de mejora

| # | Acción | Responsable(s) | Estado |
|:---:|---|---|:---:|
| 1 | Terminar el despliegue de PostgreSQL y Quarkus en Render desde GitHub, con la API pública conectada a la base en la nube | Jenny Pescador | ✅ Cumplida |
| 2 | Terminar las pruebas de HU012 y validar `PUT /api/citas/{id}` | Liseth Osorio | ✅ Cumplida |
| 3 | Configurar la URL de la nube en Flutter, generar el APK de release y probarlo en un Android físico | Wilson Colmenares, Jenny Pescador | ✅ Cumplida |

---

## 🏁 Conclusión del proyecto

El equipo terminó **MediAgenda** con los dos sprints completos:

| Sprint | PHU comprometidos | PHU completados | Cumplimiento |
|---|:---:|:---:|:---:|
| Sprint 1 – Registro, login y especialidades | 11 | 11 | 100 % |
| Sprint 2 – Agendar, consultar y reprogramar citas + nube | 21 | 21 | 100 % |
| **Total del proyecto** | **32** | **32** | **100 %** |

La aplicación quedó desplegada en la nube (Quarkus + PostgreSQL en Render) y funciona en un dispositivo Android. Con ella el paciente puede registrarse, iniciar sesión, consultar especialidades, agendar citas, ver su historial y reprogramar citas. La velocidad del equipo casi se duplicó entre sprints. Las lecciones aprendidas, sobre todo anticipar la infraestructura y probar de forma continua, quedan para proyectos futuros.