# Día 77 — pprof

**Módulo:** 07 Senior Level | **Semana:** 16 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Capturar perfiles CPU, heap y goroutine con pprof
- Analizar con go tool pprof y flame graphs
- Exponer /debug/pprof de forma segura
- Comparar con Node clinic.js y NestJS profiling

---

## Teoría

**pprof** integrado: import `_ "net/http/pprof"` registra `/debug/pprof/profile`, `/heap`, `/goroutine`. `go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30` genera flame graph CPU.

Tipos perfil: **cpu** (donde tiempo CPU), **heap** (allocaciones vivas), **allocs** (total alloc histórico), **goroutine** (stacks — detecta leaks), **mutex/block** (contention).

Producción: no expongas pprof público — auth sidecar, VPN, o `kubectl port-forward`. Rate limit sampling. Alternativa: OpenTelemetry continuous profiling (Parca, Pyroscope).

Workflow: reproduce load (k6) → capture profile bajo carga → identifica top frames → optimiza → re-profile.

NestJS/Node: `--inspect`, clinic.js flame — concepto similar, tooling distinto.

Benchmark + pprof: `go test -cpuprofile=cpu.prof -bench=.` para perfilar bench específico.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

Node clinic flame ≈ go tool pprof. NestJS middleware overhead visible en CPU profile. V8 heap snapshot ≈ pprof heap.

---

## Ejemplos

### Ejemplo 1: Enable pprof

```go
import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    // app...
}
```

### Ejemplo 2: CPU profile

```go
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=30
# o archivo: go tool pprof -http=:8081 cpu.prof
```

### Ejemplo 3: Goroutine leak

```go
curl http://localhost:6060/debug/pprof/goroutine?debug=2 | head
# busca stacks repetidos en channel send
```


---

## Buenas prácticas

1. pprof no público sin auth
2. Profile bajo carga realista
3. goroutine profile para leaks
4. Flame graph top frames
5. Re-profile tras optimizar

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| pprof en internet | Info disclosure | Port-forward only |
| Profile idle | Sin insight | Load primero |
| Ignorar allocs | GC pain | heap+allocs |
| Optimizar init | No hot path | Focus top cpu |

---

## Ejercicio guiado

1. Habilita pprof en API dev.
2. k6 load 1 min.
3. CPU profile flame graph.
4. Identifica top función y documenta.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Integra Pyroscope agent para profiling continuo en staging.

---

## Recursos

- https://go.dev/blog/pprof
- https://pkg.go.dev/net/http/pprof
- https://github.com/grafana/pyroscope

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] CPU profile capturado
- [ ] Top hotspot identificado

**Siguiente:** [Día 78 — GC internals](../dia-03/dia-03.md)
