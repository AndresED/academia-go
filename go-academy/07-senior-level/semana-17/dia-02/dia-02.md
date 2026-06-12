# Día 82 — Event sourcing intro

**Módulo:** 07 Senior Level | **Semana:** 17 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Modelar agregados con event store append-only
- Reconstruir estado con replay de eventos
- Publicar eventos a proyecciones read side
- Comparar con event sourcing en NestJS/Node

---

## Teoría

**Event sourcing** persiste secuencia de eventos (`OrderCreated`, `LineAdded`, `OrderPaid`) en lugar de estado actual mutable. Estado se **reconstruye** replaying events — audit trail gratis, time travel debugging.

Event store: tabla `events(aggregate_id, version, type, payload, ts)` append-only con optimistic concurrency (`version` expected). Snapshots cada N eventos aceleran replay — `snapshots(aggregate_id, version, state_blob)`.

Comandos validan contra estado reconstruido, emiten eventos nuevos. Side effects (email, NATS) via outbox/proyecciones — no en mismo TX si external.

NestJS event sourcing libs limitadas — equipos usan EventStoreDB, custom, o Axon (Java). Go: implementación manual o `github.com/EventStore/EventStore-Client-Go`.

Complejidad: migraciones schema eventos, upcasting versiones viejas, GDPR delete complicado — usa solo si audit/historial es requisito core.

CQRS + ES: commands → events → projections read DB. Lab W17 multi-tenant puede usar ES light.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

EventStoreDB ≈ event store managed. NestJS domain events no persistidos ≠ ES — necesitas store explícito. Kafka log ≈ event stream externo.

---

## Ejemplos

### Ejemplo 1: Event store

```go
func (s *Store) Append(ctx context.Context, aggID string, expectedVer int, ev Event) error {
    _, err := s.db.ExecContext(ctx,
        `INSERT INTO events (aggregate_id, version, type, payload)
         VALUES ($1, $2, $3, $4)`,
        aggID, expectedVer+1, ev.Type(), ev.Payload())
    if isUniqueViolation(err) { return ErrConcurrency }
    return err
}
```

### Ejemplo 2: Replay

```go
func LoadOrder(ctx context.Context, store *Store, id string) (*Order, error) {
    events, err := store.Load(ctx, id)
    if err != nil { return nil, err }
    o := &Order{}
    for _, ev := range events {
        if err := o.Apply(ev); err != nil { return nil, err }
    }
    return o, nil
}
```

### Ejemplo 3: Snapshot

```go
if len(events) > 100 {
    snap := aggregate.Snapshot()
    store.SaveSnapshot(ctx, aggID, snap)
}
```


---

## Buenas prácticas

1. Optimistic concurrency version
2. Snapshots en agregados largos
3. Upcast eventos viejos
4. Outbox para side effects
5. ES solo si justificado

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Update estado sin event | No ES | Append event only |
| Sin concurrency check | Lost updates | Expected version |
| Replay sin límite | Lento | Snapshots |
| PII en events forever | GDPR | Retention policy |

---

## Ejercicio guiado

1. Event store tabla + Append/Load.
2. Order aggregate Apply events.
3. Test replay equals expected state.
4. Snapshot cada 50 events benchmark.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Proyección read model OrderListView desde event stream NATS.

---

## Recursos

- https://martinfowler.com/eaaDev/EventSourcing.html
- https://www.eventstore.com/
- https://khalilstemmler.com/articles/domain-driven-design/event-sourcing-with-domain-driven-design-introduction

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Event store append
- [ ] Replay reconstruye agregado

**Siguiente:** [Día 83 — Multi-tenant](../dia-03/dia-03.md)
