# Día 85 — Lab SaaS Multi-tenant

**Módulo:** 07 Senior Level | **Semana:** 17 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Entregar MVP SaaS multi-tenant con auth, API y mensajería
- Demostrar aislamiento tenant y pipeline CI/CD
- Integrar observabilidad y despliegue containerizado
- Presentar como proyecto portfolio backend Go

---

## Teoría

Lab final **SaaS multi-tenant**: tenants, users, projects (o dominio elegido). Registro tenant + admin user, JWT con tenant_id, CRUD proyectos scoped, evento ProjectCreated vía outbox → NATS → worker notificación log/email mock.

Arquitectura mínima hexagonal: cmd/api, cmd/worker, internal/domain, application, adapters postgres+nats. Migrations, compose dev, GitHub Actions CI, K8s Deployment+Service+Ingress ejemplo.

Observabilidad: slog JSON, `/metrics` prometheus, `/healthz` `/readyz`. Tests: unit domain, integration postgres testcontainer, e2e tenant isolation.

Portfolio: README con diagrama, decisiones ADR, instrucciones reproducir en 5 minutos `docker compose up`. Comparación honesta vs stack NestJS que conoces.

Extensión: billing stub per tenant, rate limit middleware — opcional bonus.

Este lab es la carta de presentación Go del curso — calidad producción en estructura, no necesariamente features infinitas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS SaaS boilerplates (multi-tenant Prisma) ≈ mismo feature set. Go ventaja: single binary deploy, imagen pequeña, performance. Nest ventaja: ecosystem auth/billing libs.

---

## Ejemplos

### Ejemplo 1: Tenant register

```go
func (h *TenantHandler) Register(w http.ResponseWriter, r *http.Request) {
    var req RegisterTenantRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        writeError(w, 400, err)
        return
    }
    tid, err := h.uc.RegisterTenant(r.Context(), req)
    if err != nil { writeError(w, 422, err); return }
    writeJSON(w, 201, map[string]string{"tenant_id": tid})
}
```

### Ejemplo 2: Outbox worker

```go
func (w *Worker) Run(ctx context.Context) error {
    return w.relay.Run(ctx, func(ev OutboxEvent) error {
        return w.nc.Publish(ev.Subject, ev.Payload)
    })
}
```

### Ejemplo 3: Isolation test

```go
func TestTenantIsolation(t *testing.T) {
    tokA := loginAs(t, "tenant-a", "user@a.com")
    tokB := loginAs(t, "tenant-b", "user@b.com")
    proj := createProject(t, tokA, "Secret A")
    resp := getProject(t, tokB, proj.ID)
    assert.Equal(t, 404, resp.StatusCode)
}
```


---

## Buenas prácticas

1. Tenant isolation test e2e
2. Outbox + worker NATS
3. CI GitHub Actions
4. Compose dev one-command
5. README portfolio quality

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Sin tenant in query | CVE data leak | Repo helpers scoped |
| Secrets in repo | Incident | env example only |
| Sin integration tests | Regresiones | testcontainers |
| Monolito todo main.go | No hire | Hexagonal layout |

---

## Ejercicio guiado

1. Scaffold monorepo capstone.
2. Identity + projects MVP.
3. Outbox/NATS worker.
4. CI + compose + README.

---

## Laboratorio

### Lab SaaS Multi-tenant

**Contexto:** Proyecto capstone final: plataforma SaaS B2B multi-tenant que demuestre competencias backend Go adquiridas en la academia. Debe ser reproducible y presentable como portfolio.

**Requisitos:**
- Dominio: tenants + users + projects (o equivalente acordado)
- Registro tenant y login JWT con claim tenant_id
- CRUD projects aislado por tenant — tests cross-tenant 404
- Outbox + NATS JetStream + worker consumer evento ProjectCreated
- Arquitectura hexagonal: domain, application, adapters
- Postgres migrations, docker-compose dev completo
- GitHub Actions: test -race, lint, docker build
- Manifests K8s ejemplo (Deployment, Service, Ingress)
- Observabilidad: slog JSON, /metrics, /healthz, /readyz
- README portfolio: arquitectura, quickstart, comparación NestJS

**Criterios de aceptación:**
- [ ]  `docker compose up` + migrate + seed → API responde en <2 min
- [ ]  Test e2e: tenant A no accede recursos tenant B
- [ ]  CI verde en PR con race detector
- [ ]  Imagen Docker runtime <30MB nonroot
- [ ]  README con diagrama Mermaid y ADR multi-tenant
- [ ]  Worker procesa evento outbox en <5s en test integration


---

## Reto adicional

Deploy demo en fly.io o Railway con compose adaptado — URL pública portfolio.

---

## Recursos

- https://go.dev/doc/modules/layout
- https://microservices.io/patterns/data/transactional-outbox.html
- https://12factor.net/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Capstone MVP entregado
- [ ] Portfolio README listo

**¡Felicitaciones!** Has completado el currículo Go Academy.
