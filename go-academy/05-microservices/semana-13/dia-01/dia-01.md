# Día 61 — Event-driven NATS

**Módulo:** 05 Microservicios | **Semana:** 13 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Publicar y suscribir mensajes con NATS Core y JetStream
- Implementar queue groups para consumo balanceado
- Gestionar ack, redelivery y dead-letter en JetStream
- Comparar con NestJS @EventPattern y RabbitMQ/Kafka adapters

---

## Teoría

**NATS** es broker ligero ideal para microservicios: pub/sub (`nc.Publish/subscribe`), request-reply (`nc.Request`) y **JetStream** para persistencia, at-least-once y streams. Cliente Go: `nats.Connect(url, nats.MaxReconnects(-1))`. Queue groups (`QueueSubscribe(subj, queue, handler)`) balancean entre instancias — fan-out infra sin Kafka overhead.

JetStream: crea stream con retention, consumers con ack explicit (`Ack()`, `Nak()`, `Term()`). Mensajes sin ack se redeliveran según policy. DLQ pattern: consumer max deliveries → stream alterna o handler persiste fallidos.

Payload: JSON o Protobuf; incluye `event_id`, `type`, `occurred_at`, `trace_id` en envelope. Handlers idempotentes — NATS puede entregar duplicados en at-least-once.

NestJS `@EventPattern('order.created')` con NATS transport ≈ `Subscribe` + handler. Bull/Redis es cola; NATS es mensajería con opción persistente JetStream.

Observabilidad: NATS surveyor o prometheus exporter; loguea subject, consumer, redelivery count. Health: `nc.Status() == CONNECTED`.

Testing: `nats-server` embebido en test o docker testcontainers; publica, consume, verifica ack.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

---

## Comparación con TypeScript

NestJS ClientsModule NATS ≈ nc.Publish. @EventPattern handler ≈ Subscribe callback. RabbitMQ amqp ↔ JetStream concepts similares (ack, nack, DLQ).

---

## Ejemplos

### Ejemplo 1: Connect publish

```go
nc, err := nats.Connect(os.Getenv("NATS_URL"))
js, _ := nc.JetStream()
_, err = js.Publish("orders.created", payload,
    nats.MsgId(eventID), // dedup JetStream
)
```

### Ejemplo 2: Queue subscribe

```go
nc.QueueSubscribe("orders.created", "order-workers", func(m *nats.Msg) {
    if err := handle(m.Data); err != nil {
        log.Error("handle failed", "err", err)
        return // nak en JetStream consumer
    }
    m.Ack()
})
```

### Ejemplo 3: JetStream consumer

```go
js.AddStream(&nats.StreamConfig{Name: "ORDERS", Subjects: []string{"orders.>"}})
js.Subscribe("orders.created", handler, nats.Durable("order-processor"), nats.ManualAck())
```


---

## Buenas prácticas

1. Handlers idempotentes siempre
2. MsgId para dedup JetStream
3. Queue group mismo nombre en réplicas
4. Manual ack tras persistir
5. Reconnect automático

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Auto ack antes de procesar | Pérdida en crash | ManualAck tras commit |
| Sin queue group | Duplicate processing | QueueSubscribe |
| Subject wildcard excesivo | Ruido | Subjects explícitos |
| JSON sin schema | Break silencioso | Version en envelope |

---

## Ejercicio guiado

1. Publica OrderCreated JSON a subject orders.created.
2. Dos consumers queue group — solo uno procesa cada msg.
3. Test redelivery con Nak.
4. Log trace_id del envelope.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Migrar lab worker eventos (W11) a NATS JetStream con mismo registry handlers.

---

## Recursos

- https://docs.nats.io/using-nats/developer/develop_jetstream
- https://pkg.go.dev/github.com/nats-io/nats.go
- https://docs.nats.io/nats-concepts/core-nats

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] NATS connect y publish
- [ ] Queue group verificado

**Siguiente:** [Día 62 — Outbox pattern](../dia-02/dia-02.md)
