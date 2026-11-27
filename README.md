# Propuesta TP DSW — Portal de Noticias Comparativo

Repositorio principal de propuesta, documentación y entrega del Trabajo Práctico de **Desarrollo de Software (UTN FRRo — Comisión 305)**.

## Grupo

### Integrantes (`N = 3`)
* `50955` — **Scarpecci, Tomás Agustín**
* `51434` — **Vuelta, Tomás Manuel**
* `50462` — **Aquilante, Jazmín**

### Repositorios
* **Repositorio Principal / Propuesta y Documentación:** [DSW-2024_COM305_SCARPECCI-VUELTA-AQUILANTE](https://github.com/tomasscarpecci/DSW-2024_COM305_SCARPECCI-VUELTA-AQUILANTE)
* **Frontend (`Angular 18 + TypeScript`):** [frontend app](https://github.com/tomasscarpecci/frontend-app)
* **Backend (`Node.js + Express + TypeScript + MikroORM + MongoDB`):** [backend app](https://github.com/tomasscarpecci/backend-app)

### Documentación y Seguimiento
* **Índice oficial de documentación:** [docs/README.md](./docs/README.md)
* **Metodología Scrum y flujo Git:** [docs/methodology.md](./docs/methodology.md)
* **Minutas de reunión y avance:** [docs/minutas/sprint-1-planning.md](./docs/minutas/sprint-1-planning.md)
* **Workspace de gestión (Notion):** [Workspace Desarrollo de SW](https://www.notion.so/Workspace-Desarrollo-de-SW-73c2ff5055bc4f3ea4d0dc12968b0895?pvs=4)

### Pull Requests de Entrega
* **Regularidad — Backend:** _Pendiente (se completará al cierre de Regularidad)_
* **Regularidad — Frontend:** _Pendiente (se completará al cierre de Regularidad)_
* **Aprobación Directa / Examen — Backend:** _Pendiente (se completará al cierre de AD)_
* **Aprobación Directa / Examen — Frontend:** _Pendiente (se completará al cierre de AD)_

---

## Tema

### Descripción
Aplicación web full stack que funciona como un **portal/agregador gratuito de noticias** ("un Spotify de noticias"). Las editoriales publican sus noticias clasificadas por categoría y etiquetas, y la plataforma asocia automáticamente noticias relacionadas de distintas editoriales (por similitud de título, etiquetas, categoría y proximidad temporal) para que el usuario pueda leer notas completas y comparar diferentes puntos de vista sobre un mismo hecho desde un único lugar, además de armar sus propias **Listas de Lectura** y personalizar su feed por intereses.

### Modelo

```mermaid
erDiagram
    CATEGORY {
        string id PK
        string name UK
    }

    EDITORIAL {
        string id PK
        string nombreFantasia UK
        string cuil UK
        string razonSocial
        string sitioWeb
    }

    TAG {
        string id PK
        string name UK
    }

    NEWS {
        string id PK
        string titulo
        string resumen
        string contenido
        string imagenUrl
        date fechaPublicacion
        date fechaCreacion
        string editorialId FK
        string categoryId FK
    }

    USER {
        string id PK
        string nombre
        string apellido
        string email UK
        string passwordHash
        string role
    }

    READING_LIST {
        string id PK
        string nombre
        string descripcion
        date fechaCreacion
        string userId FK
    }

    EDITORIAL ||--o{ NEWS : "publica"
    CATEGORY ||--o{ NEWS : "clasifica"
    NEWS }o--o{ TAG : "etiqueta"
    USER }o--o{ CATEGORY : "sigue intereses"
    USER ||--o{ READING_LIST : "crea"
    READING_LIST }o--o{ NEWS : "guarda"
```

*Referencia histórica del borrador inicial (2024):* [Diagrama Draw.io original](https://drive.google.com/file/d/1LGKbmAMBDoTjJfaFTT9kgwQqup--Kbi8/view?usp=sharing).

---

## Alcance Funcional

### Alcance Mínimo (`N = 3` integrantes)

#### Regularidad
| Req | Detalle |
|:-|:-|
| **CRUD simple** (`3`) | 1. CRUD Categoría (`Category`)<br>2. CRUD Editorial (`Editorial`)<br>3. CRUD Etiqueta (`Tag`) |
| **CRUD dependiente** (`2`) | 1. CRUD Noticia (`News`) `{depende de}` Editorial, Categoría y Etiquetas (`Tag`)<br>2. CRUD Lista de Lectura (`ReadingList`) `{depende de}` Usuario y Noticias *(+ CRUD Usuario `{depende de}` Categorías ya iniciado)* |
| **Listado + filtro + detalle** (`2`) | 1. Listado de Noticias filtrado por categoría, editorial, etiqueta y/o búsqueda de texto → Detalle (`GET /api/news/:id`) mostrando Noticia + Editorial + Categoría + Etiquetas y comparador automático de otras editoriales.<br>2. Listado de Editoriales filtrado por nombre → Detalle (`GET /api/editorials/:id`) mostrando perfil de la Editorial + todas sus Noticias publicadas. |
| **CUU / Epic** (`2`) | 1. **Publicar noticia:** la editorial/gestor publica una noticia seleccionando Editorial, Categoría y Etiquetas.<br>2. **Leer noticia y comparar automáticamente otras perspectivas editoriales:** al abrir una noticia, la app detecta y agrupa automáticamente noticias relacionadas de **otras editoriales** (por coincidencia de palabras clave en título, etiquetas, categoría y fechas cercanas) permitiendo contrastarlas lado a lado *(consume las noticias publicadas en CUU 1)*. |

#### Adicionales para Aprobación Directa / Examen
| Req | Detalle |
|:-|:-|
| **CRUDs completos** | CRUD completo de todas las clases de negocio del modelo (`Category`, `Editorial`, `Tag`, `News`, `ReadingList`, `User`). |
| **CUU / Epic** (`3` totales, `≥ 2` relacionados) | 1. Publicar noticia *(CUU 1)*.<br>2. Leer noticia y comparar automáticamente perspectivas de otras editoriales *(CUU 2, relacionado con CUU 1)*.<br>3. **Gestionar Listas de Lectura ("playlists de noticias") y Feed por intereses:** el usuario registrado guarda noticias publicadas en CUU 1 en sus listas de lectura (`ReadingList`) y configura sus categorías favoritas (`User ↔ Category`) para consultar un feed personalizado "Para vos" *(CUU 3, relacionado con CUU 1)*. |
| **Seguridad y Ambientes** | Login con JWT, contraseñas hasheadas (`bcrypt`), 2 niveles de acceso (`USER` lector y `ADMIN` gestor), protección de rutas en backend y frontend, y configuración por ambientes (`.env` / `environments`). |
| **Testing y Entrega** | Backend: 3 tests automatizados (1 por integrante) + 1 test de integración.<br>Frontend: ≥1 test unitario de componente + 1 test E2E.<br>Documentación OpenAPI/Swagger, evidencia de tests, deploy público con credenciales de prueba y video demo. |

### Alcance Adicional Voluntario *(Opcional — solo tras completar Aprobación Directa)*
| Req | Detalle |
|:-|:-|
| **CUU / Epic** | 1. Compartir listas de lectura públicas entre usuarios. |
| **Listados** | 1. Ranking de etiquetas/temas más cubiertos por editoriales en la última semana. |

---

## Instalación y Ejecución
Las instrucciones paso a paso para levantar cada parte del sistema se mantienen en sus repositorios respectivos:
* Backend: ver [backend-app/README.md](https://github.com/tomasscarpecci/backend-app#readme)
* Frontend: ver [frontend-app/README.md](https://github.com/tomasscarpecci/frontend-app#readme)
