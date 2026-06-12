# Día 45 — Lab Sistema de Órdenes Clean Arch

**Módulo:** 03 Clean Architecture | **Semana:** 9 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Construir sistema de órdenes con Clean Architecture completa
- Integrar Wire DI, PostgreSQL, tests unit e integración
- Aplicar observabilidad slog y errores dominio mapeados
- Entregar lab L05 portfolio Marketplace B2B

---

## Teoría

Laboratorio **L05** capstone módulo arquitectura: **Marketplace B2B** — compradores crean órdenes multi-item, consultan estado, cancelan pending. Consolida semanas 8-9: domain rich, use cases, ports/adapters, Wire, testing, slog.

Estructura obligatoria: `domain/order`, `application/create_order|get_order|cancel_order`, `infra/postgres`, `adapter/http/gin`, `cmd/api`, `migrations/`, `wire.go`. HTTP JSON API versionada `/api/v1/orders`. Sin lógica SQL en handlers.

Reglas negocio: order ≥1 line item; qty>0; cancel solo `pending`; total calculado dominio Money. Events opcional OrderCreated log slog. IDs UUID v4/v7.

Testing bar: unit tests domain + use cases fakes; integration repo postgres testcontainers; e2e create→get→cancel httptest. Coverage application/domain >75%. Wire generate en CI.

Observabilidad: JSON slog, request middleware, error mapping consistente. README architecture diagram mermaid layers. Makefile test, lint, generate, migrate.

Portfolio: deploy Docker Compose API+Postgres; OpenAPI optional; document trade-offs Clean Arch vs pragmatic simplification.

Lab órdenes: bounded context Order con create/cancel/list; wire o DI manual; tests unit + integration; OpenAPI opcional. Demuestra hexagonal completa en un servicio pequeño.

README con diagrama capas y flujo request → handler → use case → repo. Compara con módulo NestJS equivalente que el equipo ya conoce.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde HTTP o gRPC. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet. Aplica principle of least privilege en credenciales de base de datos y colas — el servicio solo necesita permisos mínimos para su bounded context.

---

## Comparación con TypeScript

Equivalente NestJS OrdersModule Clean Architecture capstone — TypeORM repo + use cases + controllers — aquí Wire + sqlx + manual mappers. Lab L05 es P3 portfolio CRUD Órdenes Clean Arch del roadmap.

---

## Ejemplos

### Ejemplo 1: Domain Submit

```go
func (o *Order) Submit() error {
    if len(o.items) == 0 {
        return ErrEmptyOrder
    }
    if o.status != OrderStatusDraft {
        return ErrInvalidTransition
    }
    o.status = OrderStatusPending
    return nil
}
```

### Ejemplo 2: Wire provider

```go
func ProvideOrderRepo(db *sqlx.DB) app.OrderRepository {
    return postgres.NewOrderRepo(db)
}

var OrderSet = wire.NewSet(
    ProvideOrderRepo,
    app.NewCreateOrder,
    app.NewCancelOrder,
    http.NewOrderHandler,
)
```

### Ejemplo 3: E2E test sketch

```go
func TestOrderLifecycle(t *testing.T) {
    srv := newTestServer(t)
    id := createOrder(t, srv, sampleCreatePayload())
    assertStatus(t, srv, id, "pending")
    cancelOrder(t, srv, id)
    assertStatus(t, srv, id, "cancelled")
}
```


---

## Buenas prácticas

1. Clean Arch layers enforced
2. Wire DI generate CI
3. Unit + integration + e2e
4. slog structured JSON
5. README diagrama capas

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| SQL en handler | Arch violation | Use case only |
| Skip Wire | main wiring spaghetti | Generate providers |
| Anemic domain | Logic in use case only | Rich Order methods |
| No integration tests | Regressions repo | testcontainers suite |

---

## Ejercicio guiado

Sigue spec lab — fases: domain, ports, postgres adapter, use cases, Wire, HTTP, tests, README.

---

## Laboratorio

### L05 — Sistema de Órdenes (Clean Arch)

**Contexto:** Marketplace B2B necesita servicio de órdenes con reglas de negocio, persistencia PostgreSQL y arquitectura mantenible.

**Requisitos:**
- Clean Architecture: domain / application / infra / adapter HTTP
- Google Wire para DI (`go generate`)
- Endpoints `/api/v1/orders`:
  - `POST` crear orden (draft→pending submit)
  - `GET /:id` detalle
  - `POST /:id/cancel` solo pending
- PostgreSQL + migraciones goose
- slog JSON + request logging middleware

**Criterios de aceptación:**
- [ ] Domain Order con AddItem, Submit, Cancel y tests unitarios
- [ ] Use cases CreateOrder, GetOrder, CancelOrder con ports mockeables
- [ ] PostgresOrderRepo integration tests testcontainers
- [ ] E2E httptest lifecycle create→get→cancel
- [ ] `go generate` + wire_gen.go commiteado
- [ ] README con diagrama capas y comandos make
- [ ] Errores dominio mapeados HTTP (404, 409, 422)
- [ ] `go test ./... -race` verde


---

## Reto adicional

Añade ListOrders paginado query side sin contaminar command use cases.

---

## Recursos

- https://github.com/google/wire
- https://golang.testcontainers.org/
- https://pkg.go.dev/log/slog

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab L05 en GitHub
- [ ] Wire + e2e verdes

**Siguiente:** [Día 46 — Goroutines](../../semana-10/dia-01/dia-01.md)
