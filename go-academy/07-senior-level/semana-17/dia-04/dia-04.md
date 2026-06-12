# Día 84 — Capstone planning

**Módulo:** 07 Senior Level | **Semana:** 17 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir alcance capstone SaaS multi-tenant integrando semanas 1-16
- Diseñar arquitectura, ADRs y plan de entregas
- Seleccionar stack: Gin/gRPC, Postgres, NATS, Docker, K8s
- Comparar con proyecto NestJS capstone equivalente

---

## Teoría

El **capstone** consolida la academia: API SaaS multi-tenant (ej. gestión proyectos/tareas) con auth JWT, CQRS light, outbox NATS, observabilidad, Docker compose dev, CI GitHub Actions, manifests K8s básicos.

Entregables planificados: diagrama C4 (context, container), ADRs decisiones clave (DB strategy, messaging), roadmap 2 semanas con milestones, definición DoD (tests -race, coverage domain, openapi, runbook deploy).

Bounded contexts sugeridos: Identity (users/tenants), Projects (core domain), Notifications (consumer). Monorepo `cmd/` múltiples binaries o monolito modular — elige y documenta.

NestJS capstone equivalente: mismos bounded contexts — compara esfuerzo wiring vs Go explícito.

Riesgos: scope creep — MVP sin ES completo si no necesario; prioriza tenant isolation + happy path API.

Rúbrica autoevaluación: hexagonal, tests integration, container <25MB, pipeline CI verde.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS capstone modules ≈ bounded contexts. TypeORM migrations ≈ golang-migrate. Bull events ≈ NATS outbox.

---

## Ejemplos

### Ejemplo 1: ADR template

```go
# ADR-001 Multi-tenant strategy
## Status: Accepted
## Context: SaaS B2B aislamiento datos
## Decision: Shared DB + tenant_id + RLS
## Consequences: Simple ops, require strict query discipline
```

### Ejemplo 2: Milestone

```go
Semana A: Identity + Projects CRUD + tenant middleware
Semana B: Outbox/NATS + Docker + CI + K8s YAML
DoD: go test -race ./..., compose up, README arquitectura
```

### Ejemplo 3: C4 snippet

```go
[User] -> [API Gin] -> [Postgres]
[API] -> [NATS] -> [Notification Worker]
```


---

## Buenas prácticas

1. Scope MVP acotado
2. ADRs decisiones arquitectura
3. DoD medible
4. Diagrama C4
5. Roadmap 2 semanas

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Big bang ES+CQRS+K8s day1 | No entrega | Incremental MVP |
| Sin tenant tests | Leak producción | Cross-tenant CI |
| Sin CI | Regresiones | Actions mínimo |
| Docs al final | Drift | ADRs desde día 1 |

---

## Ejercicio guiado

1. Escribe capstone charter 1 página.
2. Tres ADRs.
3. C4 diagram Mermaid.
4. Backlog issues GitHub milestones.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Presentación 10 min arquitectura capstone para peer review.

---

## Recursos

- https://c4model.com/
- https://adr.github.io/
- https://go.dev/doc/modules/layout

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Charter capstone
- [ ] ADRs y diagrama

**Siguiente:** [Día 85 — Lab SaaS Multi-tenant](../dia-05/dia-05.md)
