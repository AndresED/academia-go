# Día 65 — Lab Saga Pedidos

**Módulo:** 05 Microservicios | **Semana:** 13 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar checkout saga orquestada con NATS y outbox
- Persistir estado saga y compensaciones idempotentes
- Integrar discovery local y observabilidad
- Entregar demo end-to-end con tests

---

## Teoría

Lab semana 13: **checkout saga** orquestada — Order service coordina Payment e Inventory vía NATS (eventos + comandos). Outbox publica `OrderStarted`; pasos confirman o compensan.

Componentes: 3 servicios Go mínimos o monorepo `cmd/order`, `cmd/payment`, `cmd/inventory`; NATS JetStream; tablas saga + outbox en order service.

Flujo feliz: ReserveInventory → ChargePayment → ConfirmOrder. Fallo payment: ReleaseInventory + OrderFailed event. Tests e2e con NATS embebido.

Observabilidad: logs con saga_id; métricas pasos completados/fallidos. README diagrama secuencia.

Comparación NestJS: tres microservices con @EventPattern — mismo flujo, más magia en transport.

Criterio producción: reiniciar orquestador mid-saga y recuperar desde DB.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS choreography checkout ≈ eventos chain sin orquestador. Este lab es orquestación explícita — más fácil de seguir para aprendizaje.

---

## Ejemplos

### Ejemplo 1: Saga orchestrator

```go
func (o *Orchestrator) Start(ctx context.Context, orderID string) error {
    if err := o.store.Save(ctx, orderID, "reserve", Pending); err != nil { return err }
    if err := o.inv.Reserve(ctx, orderID); err != nil { return err }
    if err := o.pay.Charge(ctx, orderID); err != nil {
        _ = o.inv.Release(ctx, orderID)
        return o.store.Save(ctx, orderID, "compensated", Failed)
    }
    return o.store.Save(ctx, orderID, "done", Done)
}
```

### Ejemplo 2: NATS events

```go
nc.Publish("saga.order.started", mustJSON(map[string]string{
    "saga_id": sagaID, "order_id": orderID,
}))
```

### Ejemplo 3: Recovery job

```go
func (o *Orchestrator) Recover(ctx context.Context) error {
    pending, _ := o.store.FindPending(ctx)
    for _, s := range pending {
        if err := o.resume(ctx, s); err != nil { slog.Error("resume", "saga", s.ID, "err", err) }
    }
    return nil
}
```


---

## Buenas prácticas

1. Outbox en order service
2. Compensaciones idempotentes
3. saga_id correlación
4. Recovery job al startup
5. Tests e2e NATS

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Sin recovery | Sagas zombie | Startup Recover() |
| Compensate no idempotent | Doble release bug | Check rows affected |
| Eventos sin saga_id | Debug imposible | Envelope estándar |
| Monolito sin límites | No aprende μsvc | Servicios separados cmd/ |

---

## Ejercicio guiado

1. Scaffold 3 servicios + NATS compose.
2. Orquestador con persistencia.
3. Test happy path y fail payment.
4. Test recovery.

---

## Laboratorio

### Lab Saga Pedidos

**Contexto:** E-commerce checkout distribuido: Order, Payment e Inventory deben coordinarse sin transacción global. Implementa saga orquestada con mensajería y persistencia.

**Requisitos:**
- Order service orquesta saga con estado persistido (SQLite o Postgres)
- Payment e Inventory: handlers NATS JetStream con lógica mínima simulada
- Outbox en Order para eventos saga (started, completed, failed)
- Compensación ReleaseInventory idempotente si Charge falla
- Recovery al startup reanuda sagas PENDING
- docker-compose: nats + 3 servicios Go
- Tests e2e: happy path y fallo en paso 2

**Criterios de aceptación:**
- [ ]  Checkout feliz deja saga DONE y eventos publicados
- [ ]  Fallo payment compensa inventory y saga FAILED
- [ ]  Reinicio orquestador recupera saga PENDING
- [ ]  README con diagrama secuencia Mermaid
- [ ]  `go test ./...` incluye e2e verde


---

## Reto adicional

Añade dashboard slog metrics o Prometheus saga_duration_seconds.

---

## Recursos

- https://microservices.io/patterns/data/saga.html
- https://docs.nats.io/nats-concepts/jetstream
- https://microservices.io/patterns/data/transactional-outbox.html

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab saga e2e
- [ ] Recovery tras restart

**Siguiente:** [Día 66 — Dockerfile](../../semana-14/dia-01/dia-01.md)
