# Día 44 — Observabilidad con slog

**Módulo:** 03 Clean Architecture | **Semana:** 9 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Configurar log/slog structured logging en servicios Go
- Correlacionar logs con request ID y context
- Integrar slog con middleware Gin y use cases
- Comparar slog con NestJS Logger y Pino/Winston

---

## Teoría

**log/slog** (Go 1.21+) es logging structured stdlib: levels Debug/Info/Warn/Error, key-value pairs, JSON handler producción. Reemplaza `log.Printf` ad-hoc — searchable en Datadog/CloudWatch/Loki. NestJS Logger / Pino JSON similar output.

Setup: `slog.SetDefault(slog.New(jsonHandler))` en main — `slog.Info("server start", "addr", addr)`. **TextHandler** dev local legible. **With** attrs: `logger := slog.With("service", "orders")`. **LogValuer** types lazy expensive fields.

**Context logging**: custom handler extrae request_id de context — middleware setea `ctx = context.WithValue` + slog logger attached via `slog.NewLogLogger` pattern o pasar `*slog.Logger` en handlers. Correlate logs misma request — critical debugging distributed.

Middleware Gin: after request log method, path, status, latency_ms, request_id, user_id si auth. No loguear bodies passwords tokens — PII policy. Error level 5xx, Warn 4xx client errors opcional.

Use cases: `slog.InfoContext(ctx, "order created", "order_id", id)` — InfoContext extrae attrs from ctx if configured. Metrics complement logs — Prometheus counters semana 5 prod día.

Testing slog: `slog.New(slog.NewTextHandler(&buf, nil))` capture buffer assert contains key. Default logger swap in test teardown restore.

slog structured logging: `slog.Info("order created", "order_id", id, "tenant", tenant)`. JSON handler en prod, text en dev. Correlation id desde context en cada log.

Métricas RED (rate, errors, duration) por endpoint. NestJS Pino/Winston ↔ slog; OpenTelemetry SDK para traces distribuidos.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest Logger.log(JSON) ≈ slog.Info with attrs. CLS request id middleware ≈ context values + slog handler. Pino child logger ≈ slog.With. Nest Logger.error stack ≈ slog.Error + debug.Stack manual.

---

## Ejemplos

### Ejemplo 1: JSON handler prod

```go
func setupLogging(env string) {
    var h slog.Handler
    if env == "prod" {
        h = slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo})
    } else {
        h = slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelDebug})
    }
    slog.SetDefault(slog.New(h))
}
```

### Ejemplo 2: Middleware logging

```go
func RequestLogger(log *slog.Logger) gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()
        c.Next()
        log.Info("request",
            "method", c.Request.Method,
            "path", c.FullPath(),
            "status", c.Writer.Status(),
            "latency_ms", time.Since(start).Milliseconds(),
            "request_id", c.GetString("requestID"),
        )
    }
}
```

### Ejemplo 3: InfoContext use case

```go
func (uc *CreateOrder) Execute(ctx context.Context, cmd CreateOrderCommand) (domain.Order, error) {
    order, err := uc.buildOrder(cmd)
    if err != nil {
        return domain.Order{}, err
    }
    if err := uc.orders.Save(ctx, order); err != nil {
        slog.ErrorContext(ctx, "save order failed", "err", err)
        return domain.Order{}, err
    }
    slog.InfoContext(ctx, "order created", "order_id", order.ID())
    return order, nil
}
```


---

## Buenas prácticas

1. JSON slog en producción
2. Request ID en todo log HTTP
3. No PII/secrets en logs
4. Levels apropiados Error vs Info
5. Test log output con buffer handler

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| log.Printf sin structure | No searchable | Migrate slog |
| Log password/token | Compliance breach | Redact fields |
| Debug en prod | Cost + noise | Level Info prod |
| Sin request correlation | Debug imposible | Middleware request ID |

---

## Ejercicio guiado

1. setupLogging JSON prod / text dev.
2. RequestLogger middleware Gin.
3. Use case InfoContext order created.
4. Test capture slog buffer assert keys.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

slog handler exporting logs OpenTelemetry bridge otelslog.

---

## Recursos

- https://pkg.go.dev/log/slog
- https://go.dev/blog/slog
- https://gin-gonic.com/docs/examples/custom-middleware/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] slog JSON prod
- [ ] Request ID en logs

**Siguiente:** [Día 45 — Lab Sistema de Órdenes Clean Arch](../dia-05/dia-05.md)
