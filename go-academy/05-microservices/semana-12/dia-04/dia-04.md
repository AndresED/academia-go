# Día 59 — Interceptors

**Módulo:** 05 Microservicios | **Semana:** 12 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar unary y stream interceptors servidor y cliente
- Añadir logging, auth, recovery y tracing en cadena
- Extraer metadata para JWT y correlation id
- Comparar con guards, interceptors y pipes en NestJS

---

## Teoría

**Interceptors** envuelven RPCs servidor y cliente: `grpc.UnaryServerInterceptor` recibe `(ctx, req, info, handler)` y llama `handler(ctx, req)` o modifica. Cadena: `grpc.ChainUnaryInterceptor(logging, auth, recovery)`. Orden importa: recovery outermost captura panic de inner.

**Auth interceptor**: lee `metadata.FromIncomingContext(ctx)` → header `authorization` → valida JWT → inyecta claims en context con `context.WithValue`. Rechaza con `status.Error(codes.Unauthenticated, ...)`. NestJS `@UseGuards(JwtAuthGuard)` en gRPC controller ≈ mismo flujo en interceptor.

**Logging**: loguea `info.FullMethod`, duración, code resultante. **Recovery**: defer recover, log stack, retorna `codes.Internal`. **Tracing**: OTel span por RPC con atributos method y peer.

Stream interceptors: `StreamServerInterceptor` envuelve `grpc.ServerStream` con wrapper que intercepta `RecvMsg`/`SendMsg`. Más complejo — usa librerías `go-grpc-middleware` si necesitas muchos.

Cliente interceptors: añaden metadata outgoing, metrics, retry. `grpc.WithChainUnaryInterceptor` en dial.

Testing interceptors: pasa mock handler que verifica context enriquecido; test auth con metadata válida/inválida.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

---

## Comparación con TypeScript

NestJS global interceptors + guards ≈ ChainUnaryInterceptor orden logging→auth→handler. class-validator pipe ≈ validación en interceptor o handler. Exception filter ≈ recovery + status map.

---

## Ejemplos

### Ejemplo 1: Logging unary

```go
func loggingUnary(ctx context.Context, req any, info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler) (any, error) {
    start := time.Now()
    resp, err := handler(ctx, req)
    slog.Info("grpc", "method", info.FullMethod, "dur", time.Since(start), "err", err)
    return resp, err
}
```

### Ejemplo 2: Auth metadata

```go
func authUnary(ctx context.Context, req any, info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler) (any, error) {
    md, ok := metadata.FromIncomingContext(ctx)
    if !ok { return nil, status.Error(codes.Unauthenticated, "no metadata") }
    tok := first(md.Get("authorization"))
    sub, err := parseJWT(tok)
    if err != nil { return nil, status.Error(codes.Unauthenticated, "invalid token") }
    ctx = context.WithValue(ctx, userKey, sub)
    return handler(ctx, req)
}
```

### Ejemplo 3: Chain

```go
s := grpc.NewServer(
    grpc.ChainUnaryInterceptor(recoveryUnary, loggingUnary, authUnary),
)
```


---

## Buenas prácticas

1. Recovery outermost en cadena
2. Auth antes de handler de negocio
3. No loguear tokens completos
4. Spans OTel por FullMethod
5. Test interceptors aislados

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Interceptor orden wrong | Panic sin capture | Recovery primero |
| Metadata sin validar | Spoofing | Validar JWT firma |
| Log token completo | Leak seguridad | Truncar/redactar |
| Stream sin interceptor | Auth bypass | Stream interceptor también |

---

## Ejercicio guiado

1. Tres interceptors: recovery, logging, auth JWT.
2. RPC protegido rechaza sin token.
3. Test table metadata casos.
4. Documenta orden cadena en README.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

OpenTelemetry tracer en interceptor con propagación W3C traceparent en metadata.

---

## Recursos

- https://pkg.go.dev/google.golang.org/grpc#UnaryServerInterceptor
- https://github.com/grpc-ecosystem/go-grpc-middleware
- https://opentelemetry.io/docs/languages/go/instrumentation/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Cadena interceptors funciona
- [ ] Auth rechaza sin JWT

**Siguiente:** [Día 60 — Lab Pagos gRPC](../dia-05/dia-05.md)
