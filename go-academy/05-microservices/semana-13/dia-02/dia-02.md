# Día 62 — Outbox pattern

**Módulo:** 05 Microservicios | **Semana:** 13 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar transactional outbox en misma TX que mutación de negocio
- Publicar eventos con relay process o polling
- Garantizar at-least-once sin dual-write inconsistente
- Comparar con NestJS events + TypeORM subscribers

---

## Teoría

El **outbox pattern** evita dual-write: guardas entidad + fila outbox en **misma transacción** DB. Relay separado lee outbox pendiente y publica a NATS/Kafka, marca `published_at`. Si crash entre DB commit y publish, relay reintenta — at-least-once sin perder eventos.

Tabla outbox: `id`, `aggregate_type`, `aggregate_id`, `event_type`, `payload JSON`, `created_at`, `published_at NULL`. Índice en `published_at IS NULL`. Relay: polling cada N segundos o LISTEN/NOTIFY PostgreSQL.

NestJS emitir evento tras save sin outbox arriesga inconsistencia si broker cae. TypeORM subscriber post-commit no es atómico con insert — outbox es patrón producción.

Idempotencia en consumidores + `MsgId` en publish. Orden por aggregate_id si importa — partition key en subject `orders.{id}`.

Implementación Go: use case `tx.Exec(insert order); tx.Exec(insert outbox)`; goroutine relay con batch y backoff. Métricas: outbox lag (unpublished count).

Alternativa CDC (Debezium) lee WAL — más infra; outbox SQL es suficiente para mayoría equipos.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

---

## Comparación con TypeScript

NestJS EventEmitter2 post-save ≈ fire-and-forget sin garantía. Outbox ≈ tabla + worker Nest cron. Prisma $transaction ↔ sql.Tx outbox mismo concepto.

---

## Ejemplos

### Ejemplo 1: Outbox insert TX

```go
func (uc *CreateOrder) Execute(ctx context.Context, cmd Cmd) error {
    return uc.db.WithTx(ctx, func(tx *sql.Tx) error {
        if err := insertOrder(tx, cmd); err != nil { return err }
        return insertOutbox(tx, OutboxRow{
            EventType: "order.created", Payload: mustJSON(cmd),
        })
    })
}
```

### Ejemplo 2: Relay

```go
func (r *Relay) Run(ctx context.Context) error {
    for {
        rows, _ := r.repo.FetchUnpublished(ctx, 100)
        for _, row := range rows {
            if err := r.bus.Publish(row.EventType, row.Payload); err != nil { continue }
            r.repo.MarkPublished(ctx, row.ID)
        }
        select {
        case <-ctx.Done(): return ctx.Err()
        case <-time.After(r.interval): 
        }
    }
}
```

### Ejemplo 3: Schema

```go
CREATE TABLE outbox (
    id UUID PRIMARY KEY,
    event_type TEXT NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now(),
    published_at TIMESTAMPTZ
);
CREATE INDEX idx_outbox_pending ON outbox (created_at) WHERE published_at IS NULL;
```


---

## Buenas prácticas

1. Outbox en misma TX que agregado
2. Relay idempotente en publish
3. Métrica lag outbox
4. Consumidores idempotentes
5. MsgId o event_id dedup

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Publish antes de commit | Inconsistencia | Solo relay post-commit |
| Sin índice pending | Relay lento | Índice parcial |
| Relay sin backoff | Hot loop DB | Sleep o NOTIFY |
| Payload sin version | Break consumers | event_version field |

---

## Ejercicio guiado

1. Migración outbox table.
2. CreateOrder inserta order+outbox en TX.
3. Relay publica a NATS in-memory mock.
4. Test: crash simulado — relay publica pendientes.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

LISTEN/NOTIFY en relay en lugar de polling para latencia menor.

---

## Recursos

- https://microservices.io/patterns/data/transactional-outbox.html
- https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/
- https://pkg.go.dev/database/sql#Tx

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Outbox TX atómica
- [ ] Relay publica pendientes

**Siguiente:** [Día 63 — Sagas](../dia-03/dia-03.md)
