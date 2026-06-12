# Día 68 — Healthchecks

**Módulo:** 06 Cloud Native | **Semana:** 14 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar liveness y readiness HTTP en servicios Go
- Configurar HEALTHCHECK en Dockerfile y probes K8s
- Separar dependencias críticas en readiness
- Comparar con @nestjs/terminus HealthModule

---

## Teoría

**Health checks** distinguen: **liveness** (proceso vivo — reinicia si falla) vs **readiness** (listo para tráfico — quita de LB si falla). Go: handlers `/healthz` (liveness simple 200) y `/readyz` (verifica DB, NATS, redis).

Dockerfile `HEALTHCHECK CMD wget -qO- http://localhost:8080/healthz || exit 1` — interval, timeout, retries. Sin healthcheck, Docker considera container healthy aunque app muerta.

Readiness: timeout corto en ping DB (`ctx 2s`); si falla retorna 503 — K8s no envía tráfico. No pongas checks pesados en liveness — reinicios innecesarios.

NestJS Terminus: `HealthCheckService` con indicators DB, disk, memory ≈ readiness compuesto. `@HealthCheck()` decorator en controller.

gRPC: `grpc.health.v1` standard health service — probes gRPC nativos en K8s 1.24+.

Startup probe para apps lentas (JVM-style); Go arranca rápido — raramente necesario.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS Terminus `/health` ≈ `/readyz` compuesto. Liveness kubelet HTTP ≈ `/healthz`. Docker HEALTHCHECK ≈ mismo endpoint.

---

## Ejemplos

### Ejemplo 1: Handlers

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("ok"))
})
mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, r *http.Request) {
    if err := db.PingContext(r.Context()); err != nil {
        http.Error(w, "db down", http.StatusServiceUnavailable)
        return
    }
    w.WriteHeader(http.StatusOK)
})
```

### Ejemplo 2: Docker HEALTHCHECK

```go
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3   CMD ["/server", "-health-check"]
```

### Ejemplo 3: K8s probes

```go
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
  initialDelaySeconds: 5
readinessProbe:
  httpGet: { path: /readyz, port: 8080 }
  periodSeconds: 10
```


---

## Buenas prácticas

1. Liveness ligero
2. Readiness verifica deps
3. Timeouts cortos en ping
4. 503 en not ready
5. gRPC health si aplica

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| DB check en liveness | Restart loops | Solo en readiness |
| Health sin timeout | Probe hang | Context timeout |
| Siempre 200 | Tráfico a pod roto | Verificar deps |
| Endpoint público sin auth | Info leak | Minimal response |

---

## Ejercicio guiado

1. Añade /healthz y /readyz a API existente.
2. Test readiness falla si DB down.
3. Dockerfile HEALTHCHECK.
4. Manifiesto K8s probes YAML.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Terminus-style JSON health con status por componente en /readyz.

---

## Recursos

- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://docs.nestjs.com/recipes/terminus
- https://pkg.go.dev/google.golang.org/grpc/health

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Liveness y readiness
- [ ] K8s probes documentados

**Siguiente:** [Día 69 — docker-compose](../dia-04/dia-04.md)
