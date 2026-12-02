# AI Backend – Price Optimization System

A production-ready FastAPI service that computes optimal prices and elasticity insights with clean architecture, strong typing (Pydantic v2), robust tests, and CI/CD. This public branch is curated for recruiters and engineering teams evaluating backend skills, code quality, and delivery practices.

Note: This public branch intentionally omits the commercial data upload/download module. The private/commercial edition includes CSV ingestion, locale-aware parsing, and automated report generation with charts.

- Highlights
  - Price optimization: margin rule and constant-elasticity model
  - Elasticity analytics: own-price and cross-price (competitor)
  - Linear demand fit and revenue-maximizing price
  - Async FastAPI, JSON logging, request latency metrics (p50/p95/p99/avg)
  - Redis-backed sessions (MockRedis fallback for dev)
  - Typed contracts with Pydantic v2; clear error handling
  - Tests with pytest and GitHub Actions CI (lint, tests, coverage, Docker build)
  - Dockerized development (docker-compose) and runtime

- Tech stack
  - FastAPI, Uvicorn, Pydantic v2
  - Redis (or MockRedis for local dev)
  - Pandas, scikit-learn (for modeling utilities)
  - Pytest, flake8, GitHub Actions
  - Docker, docker-compose

- Architecture (clean and modular)
  - api/: FastAPI app, routes, middleware, DI helpers
  - services/: domain logic (pricing, elasticity, Redis manager, reports)
  - models/: Pydantic schemas for typed requests/responses
  - tests/: unit/integration tests for routes and services

- Available API endpoints (public branch)
  - GET  /status – Service health (typed)
  - GET  /metrics – Request latency metrics
  - POST /api/chat/{user_id} – Store a message in a Redis-backed session
  - GET  /api/chat/{user_id}/history – Retrieve session history
  - DELETE /api/chat/{user_id}/history – Clear session history
  - GET  /api/stream – Text streaming endpoint
  - GET  /api/stream-json – Server-Sent Events (JSON)
  - POST /api/optimize-price – Optimal price via elasticity or target margin
  - POST /api/elasticity/compute – Own-price elasticity + intercept + demand factor
  - POST /api/elasticity/compute-cross – Own and cross elasticity vs competitor
  - POST /api/optimize-price-linear – Optimal price from linear demand fit

- Quick start
  - Local
    - poetry install
    - poetry run uvicorn api.main:app --reload
    - Docs: http://127.0.0.1:8000/docs
  - Docker
    - cd docker
    - docker-compose up -d
    - API: http://127.0.0.1:8000

- Testing and quality
  - poetry run pytest -q
  - poetry run flake8 api services models --max-line-length=100 --exclude=__init__.py
  - Coverage (CI also uploads to Codecov):
    - poetry run pytest --cov=api --cov=services --cov=models --cov-report=term-missing

- CI/CD (GitHub Actions)
  - Lint with flake8
  - Run unit and integration tests (with Redis service)
  - Generate test coverage and upload to Codecov
  - Build Docker image after passing tests

- What’s not included in this branch (commercial features)
  - Data upload/download endpoints for CSV ingestion and artifact serving
  - Enriched CSV export with strategy columns and locale-aware formatting
  - Automated visual reports (PNG charts) and analytics CSVs

- Roadmap (nice-to-have for productization)
  - AuthN/AuthZ and quotas
  - Prometheus/Grafana metrics
  - LLM-based narrative insights and sensitivity classification
  - Batch ingestion and background jobs

- Author
  - Andrés Giraldo (@AndresGM7) – hello@andresgiraldo.dev – https://andresgiraldo.dev
  - License: MIT

---

# AI Backend – Sistema de Optimización de Precios (ES)

Servicio FastAPI listo para producción que calcula precios óptimos y métricas de elasticidad con arquitectura limpia, tipado fuerte (Pydantic v2), pruebas robustas y CI/CD. Esta rama pública está pensada para reclutadores y equipos técnicos que evalúan calidad, diseño y prácticas de entrega.

Nota: Esta rama pública omite intencionalmente el módulo comercial de carga/descarga de datos. La edición privada/comercial incluye ingesta CSV con detección de locales y generación automática de reportes con gráficos.

- Puntos destacados
  - Optimización de precios: regla de margen y modelo de elasticidad constante
  - Analítica de elasticidad: propia y cruzada (competidor)
  - Ajuste de demanda lineal y precio que maximiza ingresos
  - FastAPI asíncrono, logging JSON, métricas de latencia (p50/p95/p99/promedio)
  - Sesiones con Redis (MockRedis en desarrollo)
  - Contratos tipados con Pydantic v2; manejo de errores claro
  - Pruebas con pytest y CI en GitHub Actions (lint, tests, cobertura, build Docker)
  - Entorno Dockerizado (docker-compose)

- Stack
  - FastAPI, Uvicorn, Pydantic v2
  - Redis (o MockRedis para dev local)
  - Pandas, scikit-learn (utilidades de modelado)
  - Pytest, flake8, GitHub Actions
  - Docker, docker-compose

- Arquitectura (limpia y modular)
  - api/: app FastAPI, rutas, middleware, dependencias
  - services/: lógica de dominio (pricing, elasticidad, Redis manager, reportes)
  - models/: esquemas Pydantic para requests/responses tipados
  - tests/: pruebas unitarias e integración

- Endpoints disponibles (rama pública)
  - GET  /status – Estado del servicio (tipado)
  - GET  /metrics – Métricas de latencia
  - POST /api/chat/{user_id} – Guarda mensaje en sesión con Redis
  - GET  /api/chat/{user_id}/history – Historial de sesión
  - DELETE /api/chat/{user_id}/history – Limpia historial
  - GET  /api/stream – Streaming de texto
  - GET  /api/stream-json – Eventos enviados por el servidor (JSON)
  - POST /api/optimize-price – Precio óptimo vía elasticidad o margen objetivo
  - POST /api/elasticity/compute – Elasticidad propia + intercepto + factor demanda
  - POST /api/elasticity/compute-cross – Elasticidad propia y cruzada (competidor)
  - POST /api/optimize-price-linear – Precio óptimo desde demanda lineal

- Inicio rápido
  - Local
    - poetry install
    - poetry run uvicorn api.main:app --reload
    - Docs: http://127.0.0.1:8000/docs
  - Docker
    - cd docker
    - docker-compose up -d
    - API: http://127.0.0.1:8000

- Calidad y pruebas
  - poetry run pytest -q
  - poetry run flake8 api services models --max-line-length=100 --exclude=__init__.py
  - Cobertura (el CI también sube a Codecov):
    - poetry run pytest --cov=api --cov=services --cov=models --cov-report=term-missing

- CI/CD (GitHub Actions)
  - Lint con flake8
  - Pruebas unitarias e integración (con servicio Redis)
  - Generación de cobertura y subida a Codecov
  - Build de imagen Docker tras pasar tests

- Qué no incluye esta rama (características comerciales)
  - Endpoints de carga/descarga de datos para ingesta CSV y artefactos
  - Exportación CSV enriquecida con columnas estratégicas y formato por locale
  - Reportes visuales automatizados (gráficos PNG) y CSVs analíticos

- Hoja de ruta
  - Autenticación/autorización y cuotas
  - Métricas Prometheus/Grafana
  - Insights narrativos con LLM y clasificación de sensibilidad
  - Ingesta batch y trabajos en background

- Autor
  - Andrés Giraldo (@AndresGM7) – hello@andresgiraldo.dev – https://andresgiraldo.dev
  - Licencia: MIT
