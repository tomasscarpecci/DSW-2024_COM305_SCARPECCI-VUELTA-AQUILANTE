# Product Backlog — Portal de Noticias Comparativo (`N = 3`)

> **Modelo vigente:** `Category`, `Editorial`, `Tag`, `News`, `ReadingList`, `User` *(sin entidad manual `Acontecimiento`; la asociación entre noticias de distintas editoriales sobre un mismo hecho se realiza automáticamente en el backend por similitud de título, etiquetas `Tag`, categoría y cercanía temporal).*
>
> **Reglas de ejecución para continuar en cualquier PC:**
> - Trabajar **1 sola User Story por vez**.
> - Presentar plan breve antes de modificar archivos.
> - Ejecutar validaciones/build/tests y revisar `diff` al terminar cada historia.
> - No hacer `commit` ni `push` automáticamente.
> - **Nunca modificar `tp/`** (solo referencia de la cátedra).

---

## Estado Actual del Proyecto
- **Sprint activo:** Sprint 1 (Estabilización Técnica + Baseline)
- **Completada:** `US-01` ✅
- **Próxima a ejecutar:** `US-02` ⏭️ (`.gitignore` y variables de entorno en `backend-app`)

---

## Resumen de Sprints (6 Sprints de 1 semana — 138 SP)

| Sprint | Objetivo | Historias | SP | Hito |
|:-:|:-|:-|:-:|:-|
| **Sprint 1** | Baseline, Entorno y Estabilización Técnica | `US-01` a `US-08` | 21 | Base compilable y conectada |
| **Sprint 2** | Arquitectura por Capas, Contratos y Modelo (`Tag` + `ReadingList`) | `US-09` a `US-13` | 25 | API validada + Shell responsive |
| **Sprint 3** | Componentes `@Input/@Output`, 3 CRUD Simples, 2 Dependientes y Listado de Noticias | `US-14` a `US-18` | 25 | CRUDs + Filtros + Detalle #1 |
| **Sprint 4** | CUU 1, CUU 2 (Comparador automático) + Listado Editoriales + Cierre Regularidad | `US-19` a `US-22` | 21 | **REGULARIDAD READY** |
| **Sprint 5** | Autenticación JWT, 2 Roles (`USER`/`ADMIN`), Protección de Rutas y CUU 3 | `US-23` a `US-27` | 23 | Seguridad + 3 CUUs encadenados |
| **Sprint 6** | Testing (Back + Front + E2E), Swagger, Deploy, Video y Entrega Final | `US-28` a `US-32` | 23 | **APROBACIÓN DIRECTA READY** |

---

## Backlog Detallado (`US-01` – `US-32`)

### SPRINT 1 — Baseline y Estabilización Técnica (`21 SP`)

| ID | Estado | Historia | Repo | Dep. | Prio | SP | Criterios de Aceptación resumidos |
|:-:|:-:|:-|:-|:-|:-:|:-:|:-|
| `US-01` | ✅ | Propuesta actualizada (`N=3`, `Tag` + `ReadingList`) en `README.md` principal, base `docs/` con minutas en el repo principal y `Product-Backlog.md` en `Documentos/` | Principal / Ambos | — | P0 | 2 | Propuesta Mermaid con 6 entidades, `docs/README.md`, metodología y minuta #1 registradas. |
| `US-02` | ⏭️ | `.gitignore` (`.env*`), `.env.example` y variables de entorno (`PORT`, `MONGO_URI`, `DB_NAME`, `CORS_ORIGIN`) | `backend-app` | — | P0 | 3 | Backend levanta desde `.env` (Mongo local o Atlas); `.env` ignorado por Git. |
| `US-03` | ⬜ | Limpiar archivos legados que rompen `tsc` (`UserRepository*`, `UserService`, `conn`, `repository`) y corregir scripts de `package.json` | `backend-app` | `US-02` | P0 | 3 | `npm run build` (`tsc`) pasa con 0 errores; `npm run dev` y `npm start` funcionan; sin datos personales comentados. |
| `US-04` | ⬜ | Habilitar CORS, agregar `GET /health`, middleware 404 JSON y quitar rutas `/` y `/example` | `backend-app` | `US-03` | P0 | 2 | Requests desde `http://localhost:4200` pasan CORS; rutas inexistentes devuelven 404 JSON. |
| `US-05` | ⬜ | Corregir `return` faltantes en `NewController.getById`, ocultar `Clave` en respuestas JSON y arreglar `sanitizeUserInput` | `backend-app` | `US-03` | P0 | 3 | `GET /news/:id` devuelve 400/404 sin `ERR_HTTP_HEADERS_SENT`; ninguna respuesta expone `Clave`. |
| `US-06` | ⬜ | Reparar `<form>` truncado en `newscategories.component.html`, corregir payloads `PUT` (no enviar objetos populados) y `type="password"` en usuarios | `frontend-app` | `US-04` | P0 | 3 | `ng build` pasa; crear categoría y editar editorial/categoría con relaciones no devuelve 500. |
| `US-07` | ⬜ | Crear `src/environments/` (`apiUrl`) y unificar Angular 18 en Standalone Components + `provideHttpClient()` + `provideAnimationsAsync()` | `frontend-app` | `US-06` | P0 | 3 | Sin URLs hardcodeadas ni `HttpClientModule` deprecado; `ng build` dev/prod en verde. |
| `US-08` | ⬜ | Redactar instrucciones completas de instalación y ejecución en `README.md` de `backend-app` y `frontend-app` | Ambos | `US-02`, `US-07` | P1 | 2 | Un tercero puede instalar y levantar ambos proyectos siguiendo únicamente los `README.md`. |

---

### SPRINT 2 — Arquitectura por Capas, Contratos y Modelo (`25 SP`)

| ID | Estado | Historia | Repo | Dep. | Prio | SP | Criterios de Aceptación resumidos |
|:-:|:-:|:-|:-|:-|:-:|:-:|:-|
| `US-09` | ⬜ | Reorganizar `backend-app` en módulos por dominio (`categories`, `editorials`, `tags`, `news`, `reading-lists`, `users`) con capas `routes → controller → service → entity` | `backend-app` | `US-03`, `US-05` | P0 | 5 | Controladores finos delegando en servicios; `npm run build` en verde sin regresión. |
| `US-10` | ⬜ | Validación con Zod (`validateBody`, `validateObjectId`), `AppError` + error handler global (`400/404/409/500`) y contrato `/api/*` con envelope uniforme `{ message, data }` | `backend-app` | `US-09` | P0 | 5 | Entradas inválidas devuelven `400`; duplicados `409`; todos los `GET` devuelven `{ data: [...] }`. |
| `US-11` | ⬜ | Consolidar modelo definitivo: crear CRUDs `Tag` y `ReadingList`, agregar `tags` M:N + `resumen?` + `imagenUrl?` + `Date` en `News`, quitar `orphanRemoval` destructivo, hacer `User.email` único e implementar `PUT /api/users/:id` | `backend-app` | `US-09`, `US-10` | P0 | 5 | CRUD completo operativo para las 6 entidades (`/api/categories`, `/api/editorials`, `/api/tags`, `/api/news`, `/api/reading-lists`, `/api/users`). |
| `US-12` | ⬜ | Crear interfaces/modelos TS en `core/models/` y tipar todos los servicios HTTP (`Categories`, `Editorials`, `Tags`, `News`, `ReadingLists`, `Users`) incluyendo `getById` y filtros | `frontend-app` | `US-07`, `US-10`, `US-11` | P0 | 5 | Cero `any` en modelos y servicios; alineados al contrato `/api/*` y `{ data }`. |
| `US-13` | ⬜ | Layout HTML5 semántico (`header`, `nav`, `main`, `footer`) + Navbar responsive **mobile-first** (SM/MD/LG con Angular Material) + ruta Home `/` y fallback `'**'` | `frontend-app` | `US-07` | P0 | 5 | Navegación clara al abrir `/`; verificado en 375px (SM), 768px (MD) y 1280px (LG) sin scroll horizontal. |

---

### SPRINT 3 — Componentes `@Input/@Output`, CRUDs Completos y Listado de Noticias (`25 SP`)

| ID | Estado | Historia | Repo | Dep. | Prio | SP | Criterios de Aceptación resumidos |
|:-:|:-:|:-|:-|:-|:-:|:-:|:-|
| `US-14` | ⬜ | Componentes reutilizables con `@Input()` y `@Output()` (`NewsCardComponent`, `FilterBarComponent`, `FeedbackBannerComponent`) + `MatSnackBar` para manejo visual amigable de errores | `frontend-app` | `US-12`, `US-13` | P0 | 5 | Al menos 2 componentes usan `@Input()`/`@Output()`; errores HTTP muestran aviso amigable en UI. |
| `US-15` | ⬜ | Completar los **3 CRUD Simples** responsive con `ReactiveFormsModule` + Angular Material: `Category`, `Editorial`, `Tag` | `frontend-app` | `US-12`, `US-14` | P0 | 5 | Alta, listado automático en `ngOnInit`, edición y baja con validaciones en las 3 pantallas. |
| `US-16` | ⬜ | Completar los **CRUD Dependientes** responsive: `News` (con selectores `Editorial`, `Category`, `Tags[]`) y `ReadingList` (con `User` y `News[]`) + edición de `User` con `Categories[]` | `frontend-app` | `US-12`, `US-14`, `US-15` | P0 | 5 | Todas las relaciones se seleccionan, persisten y muestran correctamente desde la UI. |
| `US-17` | ⬜ | Endpoints de filtros (`GET /api/news` por `categoryId`, `editorialId`, `tagId`, `search`, `categories`; `GET /api/editorials` por `search`) + algoritmo de **asociación automática de noticias relacionadas** (`GET /api/news/:id/related` por palabras clave de título + tags + categoría + fechas cercanas, de otras editoriales) | `backend-app` | `US-11` | P0 | 5 | Filtros combinados operativos; `/news/:id/related` devuelve notas de **otras editoriales** sobre el mismo hecho. |
| `US-18` | ⬜ | **Listado + Filtro + Detalle #1 (Noticias):** `NewsListComponent` (`/news`) con `FilterBarComponent` + `NewsCardComponent` y `NewsDetailComponent` (`/news/:id` haciendo `GET /api/news/:id` mostrando `News` + `Editorial` + `Category` + `Tags`) | `frontend-app` | `US-14`, `US-17` | P0 | 5 | Filtros consultan backend; clic en card navega a `/news/:id` y muestra detalle con ≥2 clases de negocio. |

---

### SPRINT 4 — CUU 1, CUU 2 (Comparador Automático) y Cierre `REGULARIDAD READY` (`21 SP`)

| ID | Estado | Historia | Repo | Dep. | Prio | SP | Criterios de Aceptación resumidos |
|:-:|:-:|:-|:-|:-|:-:|:-:|:-|
| `US-19` | ⬜ | **CUU 1 (Publicar noticia):** flujo optimizado de publicación editorial (elegir editorial, categoría, etiquetas existentes o nuevas rápidas, título, resumen, contenido) con validaciones en back y front | Ambos | `US-16`, `US-17` | P0 | 5 | Publicar una noticia la deja inmediatamente disponible en el portal y elegible para el matching automático. |
| `US-20` | ⬜ | **CUU 2 (Comparador automático de perspectivas) + Listado/Detalle #2 (Editoriales):** sección "Otras miradas / Comparar editoriales" dentro de `/news/:id` (usando `GET /api/news/:id/related`, vista lado a lado en MD/LG y pestañas en SM) + `EditorialsListComponent` filtrado → `EditorialDetailComponent` (`GET /api/editorials/:id` mostrando Editorial + sus Noticias) | `frontend-app` | `US-14`, `US-17`, `US-18`, `US-19` | P0 | 8 | Al abrir una noticia se muestran y comparan automáticamente notas de otras editoriales; el directorio de editoriales filtra y abre su detalle con noticias. |
| `US-21` | ⬜ | Auditoría responsive SM/MD/LG, pulido UX/UI, estados vacíos/loading y pruebas manuales de extremo a extremo de todos los requisitos de Regularidad | `frontend-app` | `US-15`–`US-20` | P0 | 3 | 0 errores en consola; 100% de vistas usables en 375px, 768px y 1280px sin manual. |
| `US-22` | ⬜ | Cierre documental Regularidad: actualizar `README.md` principal con links a PRs, recopilar minutas S1–S4, verificar requisitos `tp/docs.md` y ensayar defensa de Regularidad | Principal / Ambos | `US-20`, `US-21` | P0 | 5 | Checklist completo de Regularidad en verde y PRs listas para presentar. |

---

### SPRINT 5 — Autenticación, 2 Roles, Protección de Rutas y CUU 3 (`23 SP`)

| ID | Estado | Historia | Repo | Dep. | Prio | SP | Criterios de Aceptación resumidos |
|:-:|:-:|:-|:-|:-|:-:|:-:|:-|
| `US-23` | ⬜ | Módulo `auth` en backend (`bcryptjs`, JWT, `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, campo `role`: `USER` / `ADMIN`) | `backend-app` | `US-11` | P1 | 5 | Contraseñas hasheadas (nunca en plano); login devuelve JWT; credenciales inválidas devuelven `401`. |
| `US-24` | ⬜ | Middlewares `authenticate` y `authorize(...roles)` protegiendo endpoints de escritura/admin en `backend-app` | `backend-app` | `US-23` | P1 | 5 | Sin token → `401`; `USER` en ruta `ADMIN` → `403`; `GET` públicos accesibles; `/me/*` accesible para autenticados. |
| `US-25` | ⬜ | `AuthService`, `authInterceptor` (Bearer), `authGuard`/`roleGuard`, vistas Login/Registro y protección de rutas `/admin/*` en `frontend-app` | `frontend-app` | `US-23`, `US-24` | P1 | 5 | Un `USER` no puede entrar a `/admin/*`; navbar muestra sesión/rol; logout limpia estado. |
| `US-26` | ⬜ | **CUU 3 (encadenado con CUU 1):** gestión de **Listas de Lectura (`ReadingList`)** del usuario logueado (botón "Guardar en lista" desde `/news/:id` + vista `/my-lists`) y **Preferencias / Feed "Para vos"** (`PUT /api/users/me/categories`, `GET /api/news/feed`, vista `/my-feed`) | Ambos | `US-18`, `US-24`, `US-25` | P1 | 5 | El usuario logueado guarda noticias de CUU 1 en sus listas y consulta su feed filtrado según sus categorías favoritas. |
| `US-27` | ⬜ | Script `npm run seed` idempotente con datos realistas (`admin`, `reader`, 4 categorías, 3 editoriales, etiquetas y ≥6 noticias cruzadas sobre mismos temas para demostrar el comparador automático) | `backend-app` | `US-11`, `US-23` | P1 | 3 | Ejecutar `seed` deja el portal listo para navegar, comparar editoriales y probar ambos roles sin duplicar datos. |

---

### SPRINT 6 — Testing, Swagger, Deploy y Cierre `APROBACIÓN DIRECTA READY` (`23 SP`)

| ID | Estado | Historia | Repo | Dep. | Prio | SP | Criterios de Aceptación resumidos |
|:-:|:-:|:-|:-|:-|:-:|:-:|:-|
| `US-28` | ⬜ | **Testing Backend:** configurar Vitest/Jest + Supertest + **3 tests automatizados** (1 por integrante, ej. matching relacionado, auth, reading-list) + **1 test de integración** HTTP+DB | `backend-app` | `US-24`, `US-26` | P1 | 5 | `npm test` corre ≥4 suites en verde; cada integrante tiene commit propio con su test. |
| `US-29` | ⬜ | **Testing Frontend:** reparar specs + **≥1 test unitario real de componente** (`NewsCardComponent`/`FilterBarComponent` probando `@Input`/`@Output`) + **1 test E2E** (Playwright) | `frontend-app` | `US-20`, `US-25` | P1 | 5 | `npm test` y `npm run e2e` pasan en verde de forma reproducible. |
| `US-30` | ⬜ | **Documentación de API:** OpenAPI 3.0 + Swagger UI en `/api-docs` y respaldo en `backend-app/docs/openapi.yaml` | `backend-app` | `US-24`, `US-26` | P1 | 3 | Todos los endpoints, esquemas, errores y Bearer Auth documentados y probables en `/api-docs`. |
| `US-31` | ⬜ | **Deploy productivo:** MongoDB Atlas + Backend (Render/Railway) + Frontend (Vercel/Netlify con rewrites SPA) + `seed` + smoke test con ambos roles | Ambos | `US-27`, `US-30` | P1 | 5 | App pública operativa sin errores CORS ni 404 al recargar rutas Angular. |
| `US-32` | ⬜ | **Cierre AD:** evidencia de tests, video demo (5–8 min), actualización final de `README.md` principal (links PRs, deploy, video, credenciales) y envío por formulario oficial | Principal / Ambos | `US-28`, `US-29`, `US-31` | P1 | 5 | 100% de la columna "Aprobación" de `tp/docs.md` completa y verificada. |
