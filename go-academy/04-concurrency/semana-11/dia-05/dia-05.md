# Día 55 — Lab Worker Eventos

**Módulo:** 04 Concurrencia | **Semana:** 11 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Construir procesador de eventos con worker pool y graceful shutdown
- Publicar métricas de throughput y errores por tipo de evento
- Integrar context, channels y WaitGroup en servicio runnable
- Entregar binario CLI + tests de concurrencia

---

## Teoría

Este lab consolida semana 11: procesarás eventos de dominio (`OrderCreated`, `PaymentCaptured`) desde channel in-memory simulando bus, con pool configurable, retry con backoff y shutdown en SIGTERM. Es el equivalente Go de un NestJS microservice con `@EventPattern` + Bull worker concurrency.

Arquitectura sugerida: `EventBus` interface con `Publish`/`Subscribe`; implementación in-memory con buffered channel; `Processor` con N workers, `HandlerRegistry` map[type]Handler. Handlers idempotentes con store dedup por event_id — preparación para semana 13 outbox.

Observabilidad mínima: contadores prometheus o expvar por event_type, errors, latency histogram. Logs estructurados con trace_id del evento. Health endpoint `/healthz` reporta workers vivos y queue depth.

Graceful shutdown: trap SIGINT/SIGTERM, stop accepting publish, close jobs after drain timeout, WaitGroup workers, flush metrics. Documenta semántica at-least-once en README.

Testing obligatorio: `-race`, test que publica 1000 eventos y verifica conteos; test shutdown mid-processing. Table tests por handler con mocks.

Extensión opcional: persistir dead-letter events en JSONL cuando handler falla tras N retries — patrón producción común antes de NATS/Kafka real.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

---

## Comparación con TypeScript

NestJS `@EventPattern('order.created')` + Bull queue ≈ Subscribe + worker pool. `@nestjs/terminus` graceful ≈ signal handling + drain. EventEmitter2 in-process ≈ channel bus lab.

---

## Ejemplos

### Ejemplo 1: Handler registry

```go
type Handler func(ctx context.Context, ev Event) error

type Registry struct {
    mu   sync.RWMutex
    m    map[string]Handler
}

func (r *Registry) Handle(ctx context.Context, ev Event) error {
    r.mu.RLock()
    h, ok := r.m[ev.Type]
    r.mu.RUnlock()
    if !ok {
        return fmt.Errorf("unknown event %q", ev.Type)
    }
    return h(ctx, ev)
}
```

### Ejemplo 2: Worker loop

```go
func (p *Processor) worker(ctx context.Context, jobs <-chan Event) {
    defer p.wg.Done()
    for {
        select {
        case <-ctx.Done():
            return
        case ev, ok := <-jobs:
            if !ok {
                return
            }
            if err := p.registry.Handle(ctx, ev); err != nil {
                p.metrics.IncErrors(ev.Type)
            }
        }
    }
}
```

### Ejemplo 3: Signal shutdown

```go
func waitShutdown(cancel context.CancelFunc) {
    sig := make(chan os.Signal, 1)
    signal.Notify(sig, syscall.SIGINT, syscall.SIGTERM)
    <-sig
    cancel()
}
```


---

## Buenas prácticas

1. Handlers idempotentes con dedup store
2. Pool size configurable por env
3. SIGTERM drain con timeout
4. Tests con -race obligatorios
5. Métricas por event_type

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Handler panic | Crash worker | Recover o err return |
| Unbounded queue | OOM | Buffer + backpressure |
| No dedup | Double processing | Idempotency key store |
| Shutdown instantáneo | Event loss | Drain policy documentada |

---

## Ejercicio guiado

1. Scaffold `cmd/eventworker` con cobra flags `--workers`, `--queue-size`.
2. Implementa bus in-memory + 3 handlers.
3. Métricas expvar o prometheus /metrics.
4. Tests + README arquitectura.

---

## Laboratorio

### Lab Worker Eventos

**Contexto:** E-commerce necesita procesar eventos de pedidos de forma concurrente y resiliente antes de migrar a NATS. Debes entregar un worker in-process production-ready en estructura.

**Requisitos:**
- CLI `eventworker` con flags workers (default 4) y queue-size (default 256)
- Tipos de evento: OrderCreated, PaymentCaptured, OrderShipped con JSON payload
- Registry de handlers extensible; al menos 3 handlers con lógica distinta
- Dedup por event_id en memoria (map + mutex o sync.Map)
- Graceful shutdown en SIGINT/SIGTERM con timeout configurable (default 30s)
- Métricas: events_processed_total, errors_total, queue_depth
- Tests: table-driven handlers, integration 1000 events, `-race` green

**Criterios de aceptación:**
- [ ]  `go test ./... -race` pasa sin data races
- [ ]  Shutdown drena cola o documenta eventos descartados con log
- [ ]  Métricas reflejan conteos exactos en test integration
- [ ]  README con diagrama pipeline y comparación NestJS EventPattern
- [ ]  Handlers idempotentes demostrados con evento duplicado


---

## Reto adicional

Añade retry exponential backoff por handler y dead-letter file `dlq.jsonl` con tests.

---

## Recursos

- https://go.dev/blog/pipelines
- https://pkg.go.dev/os/signal
- https://prometheus.io/docs/guides/go-application/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab worker completo
- [ ] Graceful shutdown testeado

**Siguiente:** [Día 56 — Protobuf](../../semana-12/dia-01/dia-01.md)
