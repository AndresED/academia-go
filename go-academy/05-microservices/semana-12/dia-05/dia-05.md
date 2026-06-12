# Día 60 — Lab Pagos gRPC

**Módulo:** 05 Microservicios | **Semana:** 12 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Entregar microservicio Payment gRPC con CRUD y validación proto
- Implementar cliente de prueba y tests de integración
- Aplicar interceptors auth, logging y mapeo de errores
- Documentar contrato y comparación con NestJS gRPC payment module

---

## Teoría

El lab integra semana 12: servicio **Payment** con RPCs `CreatePayment`, `GetPayment`, `RefundPayment` sobre proto versionado. Persistencia in-memory o SQLite para simplicidad; capa use case hexagonal como semanas 7-9.

Flujo: cliente gRPC → interceptors → handler → use case → repo. Idempotency key en `CreatePayment` header metadata evita cargos duplicados — patrón producción Stripe-like.

Tests: servidor bufconn + cliente real; casos happy, NotFound, InvalidArgument, Unauthenticated. CI ejecuta `go test -race`.

Documenta proto en README; incluye `grpcurl` examples y Makefile `make proto run test`.

Comparación NestJS: módulo Payment con `@GrpcMethod`, DTOs generados, guard JWT — mismo boundaries, distinto wiring.

Extensión: grpc-gateway HTTP JSON facade para un RPC (GetPayment) — preview BFF pattern.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS Payment microservice gRPC transport ≈ este lab. TypeORM entity ↔ domain Payment + proto mapper. Stripe webhook sería HTTP separado — no mezclar en mismo handler gRPC.

---

## Ejemplos

### Ejemplo 1: CreatePayment

```go
func (s *PaymentServer) CreatePayment(ctx context.Context, req *payv1.CreatePaymentRequest) (*payv1.Payment, error) {
    key := first(metadata.ValueFromIncomingContext(ctx, "idempotency-key"))
    p, err := s.uc.Create(ctx, CreateCmd{Amount: req.AmountCents, Currency: req.Currency, IdemKey: key})
    if err != nil { return nil, toGRPC(err) }
    return toProto(p), nil
}
```

### Ejemplo 2: Integration test

```go
lis := bufconn.Listen(1024 * 1024)
s := grpc.NewServer()
payv1.RegisterPaymentServiceServer(s, srv)
go s.Serve(lis)
conn, _ := grpc.DialContext(ctx, "bufnet", grpc.WithContextDialer(...), grpc.WithInsecure())
client := payv1.NewPaymentServiceClient(conn)
```

### Ejemplo 3: Idempotency store

```go
func (r *MemRepo) CreateIdempotent(ctx context.Context, key string, p Payment) (Payment, error) {
    if key != "" {
        if existing, ok := r.idem[key]; ok { return existing, nil }
    }
    r.idem[key] = p
    return p, nil
}
```


---

## Buenas prácticas

1. Proto como contrato único
2. Idempotency en Create
3. Interceptors auth+logging
4. Tests bufconn integration
5. README con grpcurl

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Sin idempotency | Pagos duplicados | Metadata idempotency-key |
| Montos en float proto | Precisión | int64 cents |
| Repo sin mutex | Race en tests | Mutex o channel owner |
| Errores genéricos | Debug difícil | codes específicos |

---

## Ejercicio guiado

1. Scaffold payment service hexagonal.
2. Proto + generación.
3. Tres RPCs implementados.
4. Cliente cmd + tests.

---

## Laboratorio

### Lab Pagos gRPC

**Contexto:** Plataforma fintech necesita servicio de pagos interno vía gRPC antes de integrar pasarela externa. Entrega servicio completo con contrato proto, persistencia y auth.

**Requisitos:**
- Proto `payment/v1` con CreatePayment, GetPayment, RefundPayment
- Montos en int64 cents; currency ISO 4217 validada
- Idempotency-key en metadata para CreatePayment
- Interceptors: recovery, logging estructurado, JWT auth
- Repo in-memory o SQLite con tests integration bufconn
- CLI cliente `payment-cli` con subcomandos create/get/refund
- Mapeo errores dominio → codes gRPC documentado

**Criterios de aceptación:**
- [ ]  `go test ./... -race` verde
- [ ]  CreatePayment duplicado con misma idempotency-key retorna mismo payment
- [ ]  RPC sin JWT retorna Unauthenticated
- [ ]  README con diagrama y comandos grpcurl
- [ ]  Makefile targets: proto, run, test


---

## Reto adicional

Añade métricas Prometheus grpc_server_handled_total por method y dashboard JSON ejemplo.

---

## Recursos

- https://grpc.io/docs/languages/go/quickstart/
- https://github.com/fullstorydev/grpcui
- https://buf.build/docs/breaking/rules/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab pagos gRPC completo
- [ ] Idempotency demostrada

**Siguiente:** [Día 61 — Event-driven NATS](../../semana-13/dia-01/dia-01.md)
