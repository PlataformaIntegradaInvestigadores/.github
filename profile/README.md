# Centinela

Plataforma científica multi-servicio para investigadores: búsqueda de literatura académica (integrada con Scopus), análisis de redes de coautoría, consenso social sobre publicaciones, predicción de producción científica, búsqueda semántica asistida por LLM (RAG), analítica explicativa y predictiva de temas, gobernanza algorítmica, recomendación ética de equipos de investigación y moderación de discurso de odio con revisión humana.

El sistema está dividido en varios repositorios independientes, cada uno con su propio ciclo de vida, historial y pipeline de CI/CD, orquestados como microservicios sobre una red Docker compartida.

Los repos públicos de este org son de solo lectura para quien no sea miembro — se puede clonar y explorar libremente, pero escribir (push, merge) requiere ser parte de la organización. No hay flujo de contribución externa abierto.

## Arquitectura

```mermaid
flowchart TB
    Cliente(["Cliente / navegador"]) --> Frontend

    subgraph Frontend["centinela-front — Angular 16"]
        direction TB
        FE[Estáticos + proxy]
    end

    Frontend -->|"/api /ws /media"| Gateway

    subgraph Gateway["gateway-service — nginx"]
        direction TB
        GW["Routing central + auth_request"]
    end

    Gateway --> Identity
    Gateway --> Social
    Gateway --> Search
    Gateway --> SearchBff
    Gateway --> Predictive
    Gateway --> RAG
    Gateway --> Governance
    Gateway --> Analytics
    Gateway --> Recommender

    subgraph Identity["identity-service"]
        direction TB
        ID["Django + SimpleJWT"] --> IDDB[(PostgreSQL)]
    end

    subgraph Social["social-service"]
        direction TB
        SO["Django + Daphne + Channels + Celery"] --> SODB[(PostgreSQL pgvector)]
        SO --> SORD[(Redis)]
    end

    subgraph Search["search-service"]
        direction TB
        SE["Django + Gunicorn"] --> SENEO[(Neo4j)]
        SE --> SEMONGO[(MongoDB)]
        SE -.->|Scopus API| SCOPUS[(Scopus)]
    end

    subgraph SearchBff["search-bff-service"]
        direction TB
        MS["FastAPI — bridge v2→v1"]
    end
    MS -.-> SE

    subgraph Predictive["predictive-service"]
        direction TB
        PR["FastAPI + LightGBM"] --> PRFILE[("Modelo pre-entrenado")]
    end

    subgraph RAG["rag-service"]
        direction TB
        RG["FastAPI + FAISS + reranking"] --> OLLAMA["Ollama — gemma3:4b"]
    end

    subgraph Governance["governance-service"]
        direction TB
        GV["FastAPI — políticas, revisión humana y auditoría"] --> GVDB[(PostgreSQL)]
    end
    GV -.->|"Q&A"| SE
    GV -.->|"respuestas RAG"| RG
    GV -.->|"recomendaciones"| ER

    subgraph Analytics["analytics-service"]
        direction TB
        AN["FastAPI"] --> ANDB[("SQLite — snapshots versionados")]
    end

    subgraph Recommender["ethical-recommender-service"]
        direction TB
        ER["FastAPI + embeddings (MiniLM)"] --> ERFILE[("Embeddings y metadatos offline")]
    end

    SO -->|"red interna"| HateSpeech

    subgraph HateSpeech["hatespeech-service"]
        direction TB
        HS["FastAPI — clasificación + cola de revisión"] --> HSDB[(PostgreSQL)]
    end
```

Todos los backends comparten una red Docker externa y se resuelven entre sí por alias de servicio (nunca `localhost`). El frontend nunca habla directo con un backend — todo pasa por `gateway-service`, que centraliza el ruteo `/api/<servicio>/` y la validación de auth. La excepción es `hatespeech-service`: no tiene ruta en el gateway y solo lo llama `social-service` por la red interna, con una clave compartida.

La generación de Q&A, las recomendaciones y las preguntas al RAG no van directo a su servicio: el gateway las dirige a `governance-service`, que evalúa la respuesta y la entrega, la retiene para revisión humana o la deniega.

## Repositorios

| Repo | Rol | Stack |
|---|---|---|
| [`centinela-front`](https://github.com/PlataformaIntegradaInvestigadores/centinela-front) | SPA — UI de toda la plataforma | Angular 16 + Material + Tailwind |
| [`gateway-service`](https://github.com/PlataformaIntegradaInvestigadores/gateway-service) | Gateway central de routing y auth | nginx |
| [`identity-service`](https://github.com/PlataformaIntegradaInvestigadores/identity-service) | Autenticación e identidad de usuarios | Django 5 + SimpleJWT + PostgreSQL |
| [`social-service`](https://github.com/PlataformaIntegradaInvestigadores/social-service) | Feed social, consenso, jobs, comentarios (WebSocket) | Django 5 + Channels + Celery + pgvector + Redis |
| [`search-service`](https://github.com/PlataformaIntegradaInvestigadores/search-service) | Motor de búsqueda: grafo de autores/artículos/afiliaciones, integración Scopus, dashboards | Django 5 + Neo4j + MongoDB |
| [`search-bff-service`](https://github.com/PlataformaIntegradaInvestigadores/search-bff-service) | Fachada v2 estable sobre la API v1 de `search-service` | FastAPI |
| [`predictive-service`](https://github.com/PlataformaIntegradaInvestigadores/predictive-service) | Predicción de producción científica por afiliación | FastAPI + LightGBM |
| [`rag-service`](https://github.com/PlataformaIntegradaInvestigadores/rag-service) | Búsqueda semántica asistida por LLM sobre el corpus de Scopus | FastAPI + FAISS + Ollama (Gemma 3) |
| [`governance-service`](https://github.com/PlataformaIntegradaInvestigadores/governance-service) | Gobernanza algorítmica (Componente E de Centinela V3): evalúa Q&A, RAG y recomendaciones contra políticas versionadas, retiene casos para revisión humana y audita cada decisión | FastAPI + PostgreSQL |
| [`analytics-service`](https://github.com/PlataformaIntegradaInvestigadores/analytics-service) | Analítica explicativa y predictiva de temas: curaduría de datos, series temporales, pronósticos de referencia y evaluación | FastAPI + SQLite |
| [`ethical-recommender-service`](https://github.com/PlataformaIntegradaInvestigadores/ethical-recommender-service) | Recomendación de colaboradores para completar un equipo, con re-ranking que cuida la equidad entre instituciones y autores de baja visibilidad | FastAPI + embeddings (MiniLM) |
| [`hatespeech-service`](https://github.com/PlataformaIntegradaInvestigadores/hatespeech-service) | Moderación de discurso de odio en posts y comentarios: clasificación, ocultamiento con advertencia, reportes de usuarios y cola de revisión humana con auditoría | FastAPI + PostgreSQL + modelo QLoRA (Qwen2.5-3B) |

## Patrón de arquitectura

Los 10 backends (Django y FastAPI) siguen el mismo esquema de capas — **Clean/Hexagonal Architecture** — para que moverse entre repos sea predecible:

```
<módulo>/
  domain/            # entidades y contratos de repositorio, sin dependencias externas
    entities/
    repositories/
  application/        # casos de uso y lógica de orquestación
    use_cases/
    services/
  infrastructure/      # el mundo exterior: HTTP, DB, migraciones
    api/v1/
      views/            # (o endpoints/ en FastAPI)
      serializers/       # (o schemas/ en FastAPI)
      urls/
    migrations/
  tests/               # test_*.py (pytest / pytest-django)
```

Los repos Django (`social-service`, `search-service`, `identity-service`) y los FastAPI (`search-bff-service`, `predictive-service`, `rag-service`, `governance-service`, `analytics-service`, `ethical-recommender-service`, `hatespeech-service`) mapean este mismo patrón a su forma idiomática. `predictive-service` es una variante más liviana (sin `use_cases/` explícito, servicio de un solo propósito).

## CI/CD

Todos los repos de aplicación (los 10 backends y `centinela-front`) usan la misma estructura en **GitHub Actions**, con los mismos jobs y nombres:

| Job | Qué hace |
|---|---|
| Lint | `ruff` + `black` en los backends Python, `ng lint` en el frontend |
| Tests unitarios | Tests sin dependencias externas |
| Tests de integración | Tests marcados como integración, con bases de datos reales en contenedores efímeros del job (si el repo no tiene, el job lo indica y pasa) |
| Cobertura (mínimo 90 %) | Suma la cobertura de ambos tipos de tests; el pipeline falla si no llega a 90 % |
| Build imagen Docker | Valida `docker-compose` y construye la imagen, también en los PRs |
| Deploy a servidor staging | Al mergear a `develop`: actualiza el código, reconstruye el contenedor y verifica el health check, con rollback automático si falla |

Al mergear a `main`, el mismo esquema despliega a producción.

Notas:
- `ethical-recommender-service` necesita en el servidor los artefactos offline (embeddings y CSV de autores), que no viajan en Git ni en la imagen.
- `hatespeech-service` corre en staging con un clasificador de prueba, porque el servidor no tiene GPU; el modelo real se activa por servidor con `docker-compose.gpu.yml`.

`main` se mantiene protegida y solo recibe cambios validados en `develop`.

## Convenciones

- **Branches**: `feature/*` → `develop` · `hotfix/*` → `main` · `chore/*` para tareas de mantenimiento.
- **Commits**: [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `test:`, `refactor:`, `docs:`), en inglés, con el *por qué* en el cuerpo.
- **PRs**: requieren aprobación de miembros del equipo, todas las conversaciones resueltas. Plantilla centralizada en [`.github/pull_request_template.md`](https://github.com/PlataformaIntegradaInvestigadores/.github/blob/main/.github/pull_request_template.md).
- **Código**: inglés para variables, funciones, comentarios, rutas. Sin comentarios decorativos — solo lo no obvio.
- Cada repo trae su propio `README.md` con instrucciones detalladas para levantarlo, sus variables de entorno y cómo correr sus tests.

## Cómo empezar

1. Clonar los repos que necesites junto a este org (mismo directorio padre).
2. Crear la red Docker compartida indicada en cada `docker-compose.yml`.
3. Seguir el `README.md` de cada repo — todos siguen la misma estructura (stack, cómo levantar, tests, CI/CD).
