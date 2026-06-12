# Día 80 — Memory optimization

**Módulo:** 07 Senior Level | **Semana:** 16 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Aplicar técnicas alloc reduction, pooling y sizing
- Detectar leaks con pprof heap y goroutine profiles
- Optimizar caches y estructuras de datos
- Consolidar toolkit performance Go vs NestJS

---

## Teoría

**Memory optimization** en Go combina: menos allocs (pool, preallocate, strings.Builder), estructuras compactas (`int32` vs `int` en slices masivos), y caches con TTL acotado (no unbounded maps).

Leaks: goroutine leak (channel block), map global que crece, `time.Ticker` sin Stop, DB rows.Body sin Close. pprof heap compara snapshots; goroutine profile stacks.

Caches: `ristretto`, `groupcache`, o map+mutex con max size LRU. Evita cachear todo — medir hit rate. NestJS cache-manager Redis ↔ Go redis con TTL.

Slices: reutiliza con `s = s[:0]` manteniendo cap si batch processing. `copy` vs append según caso.

Checklist optimización: bench → pprof → escape → fix → re-bench. Documenta % mejora y coste complejidad.

Producción: set memory limits K8s alineados con profiling — OOMKill indica limits o leak.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS memory leaks event listeners ↔ goroutine leaks. Redis cache patterns iguales. Node heap snapshot ↔ pprof heap.

---

## Ejemplos

### Ejemplo 1: Slice reuse

```go
func processBatch(buf []Result, items []Item) []Result {
    buf = buf[:0]
    for _, it := range items {
        buf = append(buf, transform(it))
    }
    return buf
}
```

### Ejemplo 2: LRU cache

```go
type LRU struct {
    max int
    m   map[string]*list.Element
    l   *list.List
}
// Get/Put con evicción
```

### Ejemplo 3: Leak ticker

```go
ticker := time.NewTicker(time.Second)
defer ticker.Stop() // obligatorio
```


---

## Buenas prácticas

1. Ticker Stop siempre
2. Caches con límite tamaño
3. Slice reuse en batches
4. pprof heap diff leaks
5. Documentar ganancia bench

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Map cache infinito | OOM | LRU+TTL |
| Subslice leak | GC retiene array | Copy o alloc new |
| Pool incorrecto | Race | Reset state Put |
| Optim sin SLA | ROI negativo | SLO driven |

---

## Ejercicio guiado

1. Audit memoria servicio existente.
2. Fix un leak (ticker/rows/goroutine).
3. Pool o preallocate en hot path.
4. Informe antes/después métricas.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Informe performance semana 16: bench, pprof, GC, escape — playbook equipo.

---

## Recursos

- https://go.dev/wiki/Performance
- https://segment.com/blog/allocation-efficiency-in-high-performance-go-services/
- https://github.com/dgraph-io/ristretto

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Leak corregido
- [ ] Hot path optimizado medido

**Siguiente:** [Día 81 — CQRS](../../semana-17/dia-01/dia-01.md)
