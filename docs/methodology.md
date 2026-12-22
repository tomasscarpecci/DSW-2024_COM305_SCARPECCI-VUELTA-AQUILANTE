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
* **Commits:** ver convención vigente detallada abajo. Cada integrante commitea desde su propia cuenta GitHub para registrar aportes individuales.
* **Pull Requests y revisión:** una Pull Request acotada por User Story, con mínimo 1 aprobación de otro integrante antes de integrar en `main` mediante **Squash and merge** (ver reglas abajo).

### Integración y Pull Requests (`Squash and merge`)

*Vigente a partir de `US-11` en los tres repositorios (`DSW-2024_COM305_SCARPECCI-VUELTA-AQUILANTE`, `backend-app` y `frontend-app`).*

* **Motivo:** evitar líneas duplicadas en `main` (cuando un merge commit repite el mensaje del commit de implementación) y conservar siempre el número de PR en el historial.
* **Estrategia de merge:** utilizar únicamente **`Squash and merge`** al integrar una Pull Request en `main`.
* **Mensaje del squash:** el título de la PR debe seguir la convención de commits vigente (`US-XX | tipo(alcance): descripción en español`); GitHub agregará automáticamente ` (#N)` al final del commit en `main`.
* **Trazabilidad 1 a 1:** `1 US = 1 rama = 1 PR = 1 commit en main`.
* **Limpieza post-merge:** una vez mergeada la PR, borrar la rama remota y la rama local, y no reutilizarla. Para sincronizar `main` local:
  ```bash
  git checkout main && git pull origin main && git branch -D <rama>
  ```
  *(Con squash, `git branch -d` puede rechazar el borrado porque los commits originales de la rama no aparecen en `main`; usar `-D` únicamente después de confirmar que la PR fue mergeada).*
* **Historial previo:** el historial anterior a esta decisión (`US-02` a `US-10`) queda tal como está; no se reescribe `main` (sin `rebase` ni `force push`).

### Convención de commits

*Convención interna del equipo para mejorar la trazabilidad entre commit, User Story, rama y Pull Request, sin alterar los requisitos de Git, PR/MR, aportes individuales y gestión ágil exigidos por la cátedra.*

Todos los commits futuros asociados a una User Story deben utilizar:

`US-XX | tipo(alcance): descripción en español`

Donde:

- `US-XX` identifica la User Story vinculada.
- `tipo` indica la naturaleza técnica del cambio (en inglés, sin traducir).
- `alcance` identifica el repositorio, módulo o área afectada (`backend`, `frontend`, `docs`, `auth`, `api`, `proyecto`, u otro módulo concreto) cuando corresponda.
- `descripción` resume la modificación en español, en minúsculas, en infinitivo, de forma breve, concreta y sin punto final.

Tipos admitidos:

- `feat`: nueva funcionalidad.
- `fix`: corrección de un defecto.
- `chore`: mantenimiento o tarea técnica sin nueva funcionalidad.
- `docs`: cambios exclusivamente documentales.
- `refactor`: reorganización sin cambiar el comportamiento esperado.
- `test`: incorporación o modificación de pruebas.
- `build`: cambios en compilación o dependencias.
- `ci`: cambios en integración continua.
- `perf`: mejoras de rendimiento.
- `style`: formato sin cambio funcional.

Ejemplos válidos:

- `US-03 | chore(backend): limpiar código legado y corregir scripts`
- `US-04 | feat(backend): habilitar CORS, health check y manejo de rutas inexistentes`
- `US-05 | fix(backend): corregir endpoints y proteger datos de usuarios`
- `US-06 | fix(frontend): reparar formulario de categorías y payloads de edición`
- `US-07 | refactor(frontend): centralizar ambientes y migrar a componentes standalone`
- `US-08 | docs(proyecto): documentar instalación y ejecución`
- `US-23 | feat(auth): implementar registro e inicio de sesión con JWT`
- `US-28 | test(backend): agregar pruebas automatizadas y de integración`

Reglas especiales:

- Si el cambio no corresponde a una User Story, usar otro identificador real del tablero (por ejemplo, `BUG-XX | fix(backend): descripción` o `DOC-XX | docs(proyecto): descripción`). No inventar identificadores ni usar `US-XX` cuando el commit no corresponde a una User Story real.
- No traducir los tipos técnicos (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `build`, `ci`, `perf`, `style`); escribir en español la descripción posterior a los dos puntos.
- Esta convención reemplaza, únicamente para commits futuros, al formato anterior: `tipo(alcance): descripción [US-XX]`.
- No se modifica ni reescribe el historial existente (no hacer rebase, reset, amend ni force push sobre commits históricos como `US-02`, ni renombrar ramas ya existentes).

---

## 7. Protocolo de Uso Controlado de IA
* Se trabaja **una única User Story por vez** (nunca un Sprint completo de una sola vez).
* Ciclo obligatorio por historia: `PLAN → IMPLEMENTACIÓN → BUILD → TEST → DIFF → REVISIÓN → COMMIT`.
* Ningún código se mergea sin que su autor comprenda y pueda explicar su funcionamiento en la defensa oral.
