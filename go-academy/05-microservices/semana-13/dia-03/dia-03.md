# Día 63 — Sagas

**Módulo:** 05 Microservicios | **Semana:** 13 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Diseñar sagas coreografía vs orquestación para transacciones distribuidas
- Implementar compensating transactions en pasos fallidos
- Coordinar timeouts y estado de saga persistente
- Comparar con NestJS saga patterns y Temporal workflows

---

## Teoría

Las **sagas** coordinan transacciones distribuidas sin 2PC: secuencia de pasos locales con **compensaciones** si un paso falla. **Orquestación**: servicio central envía comandos y escucha eventos. **Coreografía**: servicios reaccionan a eventos sin coordinador — más desacoplado, más difícil de debuggear.

Cada paso: ejecutar acción + registrar estado saga (`PENDING`, `COMPLETED`, `COMPENSATING`). Compensación: `CancelPayment`, `ReleaseInventory` — debe ser idempotente. Timeout global cancela pasos pendientes via context.

Persistencia saga: tabla `saga_instances` con JSON state machine. Reinicio proceso recupera sagas incompletas — critical en prod.

NestJS no tiene saga built-in; equipos usan Temporal, Camunda o custom. Go: librería `github.com/uber-go/tally` no — usa state machine manual o Temporal SDK Go.

Comunicación: comandos vía NATS request-reply o eventos. Correlación `saga_id` en todos mensajes. Observabilidad: trace saga_id en logs.

Cuándo saga: checkout multi-servicio (payment + inventory + shipping). Evita saga si monolito modular con TX local basta.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

---

## Comparación con TypeScript

Temporal workflow ≈ orquestación saga durable. NestJS choreography con EventEmitter ≈ NATS events chain. 2PC/XA ↔ evitar — sagas son alternativa práctica.

---

## Ejemplos

### Ejemplo 1: Orquestador

```go
type CreateOrderSaga struct {
    payment PayClient
    inventory InvClient
}

func (s *CreateOrderSaga) Run(ctx context.Context, orderID string) error {
    if err := s.inventory.Reserve(ctx, orderID); err != nil { return err }
    if err := s.payment.Charge(ctx, orderID); err != nil {
        _ = s.inventory.Release(ctx, orderID) // compensate
        return err
    }
    return nil
}
```

### Ejemplo 2: State persist

```go
type SagaState string
const (
    SagaPending SagaState = "PENDING"
    SagaDone    SagaState = "DONE"
    SagaFailed  SagaState = "FAILED"
)

func (r *SagaRepo) Save(ctx context.Context, id string, step string, st SagaState) error {
    _, err := r.db.ExecContext(ctx,
        `INSERT INTO sagas (id, step, state) VALUES ($1,$2,$3)
         ON CONFLICT (id) DO UPDATE SET step=$2, state=$3`, id, step, st)
    return err
}
```

### Ejemplo 3: Compensate idempotent

```go
func (s *Inventory) Release(ctx context.Context, orderID string) error {
    res, err := s.db.ExecContext(ctx,
        `UPDATE reservations SET released=true WHERE order_id=$1 AND released=false`, orderID)
    if rows, _ := res.RowsAffected(); rows == 0 { return nil } // ya compensado
    return err
}
```


---

## Buenas prácticas

1. Compensaciones idempotentes
2. Estado saga persistido
3. saga_id en todos mensajes
4. Timeout global con context
5. Logs por paso saga

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Sin compensación | Estado inconsistente | Release/Cancel en fallo |
| Saga solo en memoria | Pérdida en crash | Persist state |
| Orquestador God | Acoplamiento | Coreografía si equipo maduro |
| Doble compensación | Efectos raros | Idempotent release |

---

## Ejercicio guiado

1. Saga 3 pasos: reserve, charge, confirm.
2. Falla charge → release inventory.
3. Persist saga state en SQLite.
4. Test recuperación tras restart simulado.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa saga con Temporal Go SDK para durabilidad automática.

---

## Recursos

- https://microservices.io/patterns/data/saga.html
- https://docs.temporal.io/develop/go
- https://www.enterpriseintegrationpatterns.com/patterns/messaging/Saga.html

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Compensación en fallo
- [ ] Estado saga persistido

**Siguiente:** [Día 64 — Service discovery](../dia-04/dia-04.md)
