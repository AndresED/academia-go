# Día 81 — CQRS

**Módulo:** 07 Senior Level | **Semana:** 17 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Separar modelos command y query con handlers dedicados
- Aplicar CQRS light sin sobre-ingeniería
- Integrar con buses y proyecciones read model
- Comparar con @nestjs/cqrs CommandBus QueryBus

---

## Teoría

**CQRS** (Command Query Responsibility Segregation) separa escrituras (commands mutan estado) de lecturas (queries optimizadas). **CQRS light** en Go: `CreateOrderHandler` vs `ListOrdersQuery` — structs distintos, mismos repos o read replica.

Command handlers: validan, mutan agregado, persisten, emiten eventos outbox. Query handlers: DTOs read-only, SQL optimizado, sin side effects. No compartas modelos si shapes divergen.

NestJS `@nestjs/cqrs`: `CommandBus.execute`, `QueryBus.execute`, handlers `@CommandHandler` — mapping directo a Go sin framework: registry map[type]Handler o métodos explícitos use case.

Cuándo CQRS: lecturas complejas (reportes, dashboards) vs escrituras simples; need scale reads independently. Evita CQRS si CRUD simple — YAGNI.

Read models: proyecciones desde eventos (preview event sourcing día 2) o vistas SQL materializadas.

Testing: commands test mutación + events; queries test SQL fixtures.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS CQRS module ≈ CommandHandler/QueryHandler registry. TypeORM write entity vs read DTO ≈ command/query separation.

---

## Ejemplos

### Ejemplo 1: Command handler

```go
type CreateOrderHandler struct {
    repo OrderRepository
    bus  EventBus
}

func (h *CreateOrderHandler) Handle(ctx context.Context, cmd CreateOrderCommand) error {
    o, err := domain.NewOrder(cmd.CustomerID, cmd.Lines)
    if err != nil { return err }
    if err := h.repo.Save(ctx, o); err != nil { return err }
    return h.bus.Publish(ctx, OrderCreated{OrderID: o.ID})
}
```

### Ejemplo 2: Query handler

```go
type ListOrdersQuery struct {
    CustomerID string
    Limit int
}

func (h *OrderQueryHandler) Handle(ctx context.Context, q ListOrdersQuery) ([]OrderDTO, error) {
    return h.readRepo.ListByCustomer(ctx, q.CustomerID, q.Limit)
}
```

### Ejemplo 3: Registry

```go
type CommandBus struct {
    handlers map[string]func(context.Context, any) error
}
```


---

## Buenas prácticas

1. Commands sin return DTO pesado
2. Queries sin side effects
3. CQRS light si CRUD simple
4. Handlers test aislados
5. Read model cuando query compleja

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| CQRS en CRUD trivial | Overhead | Use case único |
| Query muta estado | Violación CQRS | Solo commands mutan |
| Mismo model read/write | Sin beneficio | DTOs separados |
| Bus mágico global | Debug difícil | Interfaces explícitas |

---

## Ejercicio guiado

1. Split CreateOrder (command) y ListOrders (query).
2. DTOs distintos.
3. Tests separados.
4. README cuándo aplicaste CQRS.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Read model projection desde NATS events OrderCreated.

---

## Recursos

- https://martinfowler.com/bliki/CQRS.html
- https://docs.nestjs.com/recipes/cqrs
- https://khalilstemmler.com/articles/domain-driven-design/intro-to-cqrs

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Command/query separados
- [ ] Queries sin mutación

**Siguiente:** [Día 82 — Event sourcing intro](../dia-02/dia-02.md)
