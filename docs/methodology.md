# Metodología de Trabajo — Scrum Liviano (`N = 3`)

## 1. Marco de Trabajo
El equipo trabaja con **Scrum adaptado a 3 integrantes**, orientado a entregar incrementos verificables en ciclos cortos hasta alcanzar primero **Regularidad** (Sprints 1–4) y luego **Aprobación Directa / Examen** (Sprints 5–6).

### Ceremonias
| Ceremonia | Duración máx. | Frecuencia | Objetivo |
|:-|:-:|:-|:-|
| **Sprint** | 1 semana | Semanal | Entregar incremento funcional en `main` |
| **Sprint Planning + Refinement** | 45 min | Inicio del Sprint | Validar DoR, acordar contrato API y tomar historias |
| **Daily Scrum** | 10 min | Diaria / 3 veces por semana | Responder: (1) qué terminé, (2) qué haré, (3) bloqueos |
| **Sprint Review** | 30 min | Fin del Sprint | Demo en vivo sobre `main` y revisión de requisitos UTN |
| **Retrospective** | 20 min | Tras la Review | 1 acierto, 1 mejora y 1 acción concreta registrada en minutas |

---

## 2. Organización en 3 Workstreams con Rotación
Para maximizar el trabajo en paralelo y garantizar que los 3 integrantes conozcan **ambos repositorios** de cara a las defensas orales:
* **Stream A — Backend / Persistencia / API** (`backend-app`)
* **Stream B — Frontend / UI / Integración** (`frontend-app`)
* **Stream C — Integración / Full Stack / QA / Documentación** (transversal + `DSW-2024_COM305_SCARPECCI-VUELTA-AQUILANTE`)

**Regla de rotación:** ningún integrante permanece más de 2 sprints consecutivos en el mismo stream.

---

## 3. Tablero Scrum y Herramientas
* **Tracking principal:** [Workspace en Notion](https://www.notion.so/Workspace-Desarrollo-de-SW-73c2ff5055bc4f3ea4d0dc12968b0895?pvs=4) (opcionalmente complementado con GitHub Projects para vincular Issues y PRs).
* **Columnas del tablero:** `BACKLOG` → `READY` → `IN PROGRESS` → `CODE REVIEW` → `TESTING` → `DONE`.
* **Límite WIP:** máximo 1 historia `IN PROGRESS` por integrante simultáneamente.

---

## 4. Definition of Ready (DoR)
Una historia entra al Sprint solo si:
1. Tiene objetivo claro y criterios de aceptación verificables.
2. Especifica los repositorios afectados (`backend-app`, `frontend-app` o repo principal).
3. Tiene dependencias identificadas y contrato API acordado si cruza back/front.
4. Su estimación no supera **8 Story Points** (escala Fibonacci: `1, 2, 3, 5, 8`).
5. Puede probarse de forma concreta y dispone de información suficiente para implementarse.

## 5. Definition of Done (DoD)
Una historia pasa a `DONE` solo si:
1. Código implementado en rama propia sin errores de compilación (`npm run build`).
2. Todos los criterios de aceptación verificados y sin errores bloqueantes conocidos.
3. Integración frontend/backend probada en vivo cuando corresponda.
4. Tests existentes en verde (y nuevos tests pasando cuando aplique).
5. Pull Request vinculada a la historia/issue, revisada y aprobada por al menos 1 compañero.
6. Mergeada a `main` y documentación/evidencia académica actualizada cuando corresponda.

---

## 6. Estrategia Git (en `backend-app`, `frontend-app` y repo principal)
* **Rama estable:** `main` (siempre compilable; cambios ingresan por Pull Request).
* **Ramas de trabajo:** `feature/US-<num>-<slug>`, `fix/US-<num>-<slug>`, `chore/US-<num>-<slug>`.
* **Commits:** formato `tipo(alcance): descripción [US-XX]`. Cada integrante commitea desde su propia cuenta GitHub para registrar aportes individuales.
* **Revisión:** mínimo 1 aprobación de otro integrante antes de mergear a `main`.

---

## 7. Protocolo de Uso Controlado de IA
* Se trabaja **una única User Story por vez** (nunca un Sprint completo de una sola vez).
* Ciclo obligatorio por historia: `PLAN → IMPLEMENTACIÓN → BUILD → TEST → DIFF → REVISIÓN → COMMIT`.
* Ningún código se mergea sin que su autor comprenda y pueda explicar su funcionamiento en la defensa oral.
