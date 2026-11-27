# Minuta — Kickoff y Sprint 1 Planning

* **Fecha:** 23/11/2026
* **Sprint:** Sprint 1 (Estabilización Técnica + Baseline)
* **Participantes:** Scarpecci, Tomás Agustín (`50955`) · Vuelta, Tomás Manuel (`51434`) · Aquilante, Jazmín (`50462`)

---

## 1. Contexto y Diagnóstico Inicial
Antes de retomar la programación se realizaron dos auditorías técnicas:
1. Auditoría completa del estado real de `backend-app` y `frontend-app`.
2. Brecha de cumplimiento contra los requisitos oficiales de la cátedra (`tp/README.md`, `tp/FAQ.md`, `tp/docs.md`, `tp/proposal.md`).

Principales bloqueos detectados para resolver en Sprint 1:
* `backend-app`: compilación `tsc` rota por archivos legados en `src/`, sin CORS, conexión MongoDB local hardcodeada, `.env` sin proteger en `.gitignore`, `NewController.getById` sin `return`, exposición de `Clave` en respuestas JSON.
* `frontend-app`: formulario `<form>` truncado en categorías, payloads `PUT` incompatibles con el backend al enviar objetos populados, URL `localhost:3000` hardcodeada en 4 servicios y mezcla de `AppModule` con residuos Standalone.

---

## 2. Acuerdos Tomados
1. **Estructura de repositorios y documentación:**
   * `DSW-2024_COM305_SCARPECCI-VUELTA-AQUILANTE`: hub principal con la propuesta en `README.md` y la documentación oficial del TP en `docs/` (`README.md`, `methodology.md`, `minutas/`).
   * `backend-app`: repositorio independiente del backend (con `docs/README.md` apuntando al hub y futuro Swagger/evidencia de tests).
   * `frontend-app`: repositorio independiente del frontend (con `docs/README.md` apuntando al hub y futura evidencia de tests).
2. **Modelo funcional confirmado (`N = 3`, enfoque "Spotify de noticias"):**
   * **Sin entidad manual `Acontecimiento`**: las editoriales publican sus noticias directamente y el backend asocia automáticamente noticias relacionadas de distintas editoriales (por similitud de título, etiquetas `Tag`, categoría y cercanía de fechas).
   * **Entidades:** `Category`, `Editorial`, `Tag` (3 CRUD simples) + `News`, `ReadingList`, `User` (CRUDs dependientes).
   * **3 CUUs encadenados:** (1) Publicar noticia, (2) Leer noticia y comparar automáticamente otras perspectivas editoriales, (3) Gestionar Listas de Lectura (`ReadingList`) y Feed personalizado por intereses (`User ↔ Category`).
3. **Marco Scrum acordado:** Sprints de 1 semana, trabajo paralelo en 3 streams con rotación, PRs pequeñas por historia y ciclo controlado de uso de IA.

---

## 3. Compromiso del Sprint 1 (`21 SP`)

| ID | Historia | Repositorio | Estimación | Estado |
|:-:|:-|:-|:-:|:-|
| `US-01` | Kickoff, propuesta actualizada en `README.md` (`N=3`) y base `docs/` | Principal / Ambos | 2 SP | Completada |
| `US-02` | `.gitignore` (`.env*`) y variables de entorno MongoDB/puerto | `backend-app` | 3 SP | Próxima |
| `US-03` | Limpieza de archivos legados que rompen `tsc` y scripts | `backend-app` | 3 SP | Ready |
| `US-04` | Habilitar CORS, 404 JSON y `/health` | `backend-app` | 2 SP | Ready |
| `US-05` | Fix `NewController.getById`, ocultar `Clave` y sanitización | `backend-app` | 3 SP | Ready |
| `US-06` | Reparar `<form>` categorías y payloads `PUT` | `frontend-app` | 3 SP | Ready |
| `US-07` | `environments/` y unificación a Standalone + `provideHttpClient()` | `frontend-app` | 3 SP | Ready |
| `US-08` | Guías de instalación y ejecución en `README.md` | Ambos | 2 SP | Ready |

---

## 4. Acciones Inmediatas
* Commitear los cambios de `US-01` en los 3 repositorios.
* Iniciar `US-02` en rama `chore/US-02-env-config` en `backend-app`.
