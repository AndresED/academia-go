# Entrevista Go — Nivel Senior

## Arquitectura

1. **¿Cómo estructuras un servicio Go con Clean Architecture?**

2. **Dependency Injection en Go: manual vs Wire vs fx — trade-offs?**

3. **¿Cómo implementarías CQRS en Go sin over-engineering?**

4. **Outbox pattern — explica implementación.**

5. **¿Cómo diseñarías idempotencia en API de pagos?**

## Performance

6. **¿Cómo usarías pprof para diagnosticar memory leak?**

7. **¿Qué es escape analysis?**

8. **¿Cuándo optimizarías allocations vs legibilidad?**

## Concurrencia avanzada

9. **Diseña pipeline fan-out/fan-in para procesar 1M registros.**

10. **¿Cómo detectar y prevenir goroutine leaks?**

## Kubernetes

11. **Liveness vs readiness probes — diferencia y configuración Go.**

12. **¿Cómo manejar graceful shutdown en K8s?**

```go
// Patrón esperado
func main() {
    srv := &http.Server{...}
    go srv.ListenAndServe()
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM)
    <-quit
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    srv.Shutdown(ctx)
}
```

## AWS

13. **¿Cuándo Lambda vs ECS vs EKS para servicio Go?**

14. **¿Cómo estructurar secrets en AWS para app Go?**

## System design

- "Diseña sistema de notificaciones multi-canal (email, SMS, push)"
- "Diseña rate limiter distribuido"
- "Migración monolito NestJS → microservicios Go — estrategia"

## Behavioral (Senior)

- Conflicto técnico con equipo
- Decisión de no usar microservicios
- Incidente de producción y postmortem
