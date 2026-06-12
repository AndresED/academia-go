# Día 25 — HTTP en producción

**Módulo:** 02 Backend | **Semana:** 5 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Configurar http.Server con timeouts, TLS y graceful shutdown
- Exponer métricas y health checks para Kubernetes
- Aplicar hardening: headers, rate limits, trusted proxies
- Comparar despliegue Go HTTP con NestJS en contenedores

---

## Teoría

**http.Server** struct permite fine-tuning: `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, `MaxHeaderBytes`. Evita slowloris y connections colgadas — defaults ListenAndServe son peligrosos en producción. NestJS/Node tiene timeouts a nivel server también; en Go debes configurarlos explícitamente.

**Graceful shutdown**: captura SIGINT/SIGTERM, `srv.Shutdown(ctx)` con timeout 30s — deja terminar requests in-flight, rechaza nuevas con error. `context.WithTimeout` para no colgar deploy en K8s rolling update. Drain antes de exit — crítico para zero-downtime.

**Health checks**: liveness (`/healthz`) retorna 200 si proceso vivo; readiness (`/readyz`) verifica DB/cache conectados — K8s usa ambos probes distintos. No incluyas checks pesados en liveness — reinicios innecesarios. Métricas Prometheus via `prometheus/client_golang` en `/metrics` — histogramas latencia HTTP.

**Trusted proxies**: `r.RemoteAddr` miente detrás de load balancer — lee `X-Forwarded-For` solo si confías en el proxy (Ingress). chi `middleware.RealIP` con allowlist CIDR. Rate limiting por IP real o API key — ver lab L08 futuro.

Observabilidad: structured logs con request ID, OpenTelemetry traces (semana avanzada), RED metrics (Rate, Errors, Duration). pprof en endpoint admin protegido para profiling CPU/mem en staging.

Container: imagen distroless/scratch + binary estático; `USER nonroot`; expose solo puerto app. Config via env vars — `PORT`, `DATABASE_URL`. Readiness falla si migraciones pendientes — pattern init container o job.

Graceful shutdown: `server.Shutdown(ctx)` en SIGTERM drena conexiones — obligatorio en K8s. Health checks: liveness simple, readiness verifica DB/redis. NestJS Terminus module ≈ handlers `/healthz` y `/readyz` separados.

Rate limiting con token bucket (`golang.org/x/time/rate`) o middleware en API gateway. CORS solo en APIs browser-facing; servicios internos gRPC no necesitan CORS.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest `app.enableShutdownHooks()` ≈ Shutdown(ctx). `@nestjs/terminus` health ≈ /healthz + /readyz custom. Helm/K8s probes iguales para Go y Node. Nest cluster mode PM2 vs Go single binary multi-core via GOMAXPROCS — Go no necesita cluster para CPU.

---

## Ejemplos

### Ejemplo 1: Server con timeouts

```go
srv := &http.Server{
    Addr:         ":8080",
    Handler:      handler,
    ReadTimeout:  10 * time.Second,
    WriteTimeout: 30 * time.Second,
    IdleTimeout:  60 * time.Second,
}
log.Fatal(srv.ListenAndServe())
```

### Ejemplo 2: Graceful shutdown

```go
quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
if err := srv.Shutdown(ctx); err != nil {
    log.Fatal(err)
}
```

### Ejemplo 3: Readiness check

```go
func (s *Server) ready(w http.ResponseWriter, r *http.Request) {
    if err := s.db.Ping(r.Context()); err != nil {
        http.Error(w, "db down", http.StatusServiceUnavailable)
        return
    }
    w.WriteHeader(http.StatusOK)
}
```


---

## Buenas prácticas

1. Server timeouts siempre configurados
2. Graceful shutdown en main
3. Liveness vs readiness separados
4. Metrics Prometheus en producción
5. Non-root container y secrets por env

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| ListenAndServe sin timeouts | Connections zombie | http.Server struct |
| Shutdown sin timeout | Deploy colgado | context.WithTimeout |
| Readiness = liveness | Restarts loops | Probes distintos |
| Trust all X-Forwarded-For | IP spoofing | RealIP con allowlist |

---

## Ejercicio guiado

1. Server con Read/Write/Idle timeouts.
2. SIGTERM handler con Shutdown 30s.
3. /healthz y /readyz (ready ping DB mock).
4. Test shutdown no corta request en curso (httptest + goroutine).

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Expón /metrics Prometheus con histogram http_request_duration_seconds por route.

---

## Recursos

- https://pkg.go.dev/net/http#Server
- https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/
- https://prometheus.io/docs/guides/go-application/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Graceful shutdown
- [ ] Probes K8s listos

**Siguiente:** [Día 26 — Introducción a Gin](../../semana-06/dia-01/dia-01.md)
