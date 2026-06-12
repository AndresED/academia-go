# Día 58 — gRPC client

**Módulo:** 05 Microservicios | **Semana:** 12 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Crear conexiones gRPC con dial options, TLS y deadlines
- Implementar retries y timeouts con context y middleware
- Gestionar connection pooling y keepalive en clients
- Comparar con ClientsModule y @ClientGrpc en NestJS

---

## Teoría

El **cliente gRPC** usa `grpc.NewClient(target, opts...)` (Go 1.63+) o `grpc.Dial` legacy con `grpc.WithTransportCredentials`. Genera stub: `client := orderv1.NewOrderServiceClient(conn)`. Cada RPC: `client.GetOrder(ctx, req)` — el context transporta deadline y cancelación.

**Deadlines** obligatorios: `ctx, cancel := context.WithTimeout(ctx, 2*time.Second); defer cancel()`. Sin deadline, RPCs colgados consumen goroutines. Propaga trace metadata: `metadata.Pairs("trace-id", id)` en outgoing context con `metadata.NewOutgoingContext`.

Retries: gRPC retry policy en service config JSON o `grpc.WithDefaultServiceConfig` — idempotentes solo (GET-like RPCs o mutations con idempotency key). Para lógica custom, interceptor cliente reintenta `codes.Unavailable` con backoff exponencial acotado.

Connection management: una `*grpc.ClientConn` por upstream service (pool interno multiplexa streams HTTP/2). Reusa conn en lifecycle app — no dial por request. `conn.Close()` en shutdown. Keepalive client evita NAT timeout.

NestJS `ClientGrpc.getService('OrderService')` ≈ stub generado. `@Timeout(5000)` en método ≈ context.WithTimeout. Service mesh (Istio) añade mTLS y retries a nivel sidecar.

Observabilidad: OpenTelemetry grpc stats handler; loguea code, duration, method en interceptor. Circuit breaker con `sony/gobreaker` envolviendo calls críticos.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

---

## Comparación con TypeScript

NestJS ClientsModule.register + inject ≈ conn + stub en main/wire. RxJS timeout ↔ context deadline. Axios retry ↔ interceptor retry Unavailable.

---

## Ejemplos

### Ejemplo 1: Dial TLS

```go
creds, _ := credentials.NewClientTLSFromFile("ca.pem", "")
conn, err := grpc.NewClient("orders.svc:50051",
    grpc.WithTransportCredentials(creds),
    grpc.WithKeepaliveParams(keepalive.ClientParameters{Time: 30*time.Second}),
)
```

### Ejemplo 2: Call con deadline

```go
ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
defer cancel()
md := metadata.Pairs("trace-id", traceID)
ctx = metadata.NewOutgoingContext(ctx, md)
resp, err := client.GetOrder(ctx, &orderv1.GetOrderRequest{Id: id})
```

### Ejemplo 3: Retry interceptor

```go
func retryUnary(ctx context.Context, method string, req, reply any,
    cc *grpc.ClientConn, invoker grpc.UnaryInvoker, opts ...grpc.CallOption) error {
    var last error
    for i := 0; i < 3; i++ {
        last = invoker(ctx, method, req, reply, cc, opts...)
        if status.Code(last) != codes.Unavailable { return last }
        time.Sleep(time.Duration(i+1) * 100 * time.Millisecond)
    }
    return last
}
```


---

## Buenas prácticas

1. Una ClientConn por servicio upstream
2. Deadline en todo RPC
3. Retries solo idempotentes
4. Metadata para trace/auth
5. Close conn en shutdown

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Dial por request | Latencia y leak | Reusa ClientConn |
| Sin deadline | Goroutines colgadas | WithTimeout siempre |
| Retry en CreatePayment | Duplicados | Solo safe RPCs |
| Insecure en prod | MITM | TLS/mTLS |

---

## Ejercicio guiado

1. Cliente CLI `grpc-client get-order <id>`.
2. Flags: target, timeout, trace header.
3. Maneja NotFound vs Internal en exit codes.
4. Test con server bufconn.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa client wrapper con circuit breaker y métricas Prometheus por method.

---

## Recursos

- https://grpc.io/docs/guides/performance/
- https://pkg.go.dev/google.golang.org/grpc/keepalive
- https://github.com/grpc/grpc-go/blob/master/examples/features/retry/README.md

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Cliente reusa conexión
- [ ] Deadlines en RPCs

**Siguiente:** [Día 59 — Interceptors](../dia-04/dia-04.md)
