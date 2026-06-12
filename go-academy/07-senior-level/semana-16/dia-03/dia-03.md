# Día 78 — GC internals

**Módulo:** 07 Senior Level | **Semana:** 16 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Entender modelo tri-color mark-and-sweep de Go GC
- Configurar GOGC y interpretar métricas GC
- Reducir presión GC con menos allocaciones
- Comparar con V8 GC en Node/NestJS

---

## Teoría

El **GC de Go** es concurrent tri-color mark-and-sweep: minimiza stop-the-world (STW) — típicamente sub-ms en heaps moderados. No expone manual `free` — diseña para menos pointers y menos alloc rate.

**GOGC** default 100: heap crece 100% antes de próximo ciclo. `GOGC=200` reduce frecuencia GC (más RAM); `GOGC=off` solo offloading (no prod). `debug.SetGCPercent` runtime.

Métricas: `runtime.ReadMemStats` — `Alloc`, `TotalAlloc`, `NumGC`, `PauseTotalNs`. Prometheus `go_memstats_*`. GODEBUG=gctrace=1 logs ciclos — dev only.

Presión GC alta señales: allocs/op alto en bench, `TotalAlloc` rápido, CPU en `runtime.gcBgMarkWorker`. Fixes: sync.Pool, reutilizar buffers, preallocate slices `make([]T, 0, n)`.

Node V8 generational GC diferente — objetos corta vida baratos; Go structs value pueden vivir stack (escape analysis día 4).

No optimices GC antes de medir — profile heap y benchmem primero.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

V8 young/old gen ≈ Go concurrent mark. NestJS object churn en DTOs ≈ allocs Go JSON. tuning GOGC ↔ --max-old-space-size node (diferente semántica).

---

## Ejemplos

### Ejemplo 1: MemStats

```go
var m runtime.MemStats
runtime.ReadMemStats(&m)
fmt.Printf("alloc=%dMB numGC=%d
", m.Alloc/1e6, m.NumGC)
```

### Ejemplo 2: sync.Pool

```go
var bufPool = sync.Pool{New: func() any {
    return new(bytes.Buffer)
}}

func process() {
    b := bufPool.Get().(*bytes.Buffer)
    b.Reset()
    defer bufPool.Put(b)
    // use b
}
```

### Ejemplo 3: Preallocate

```go
func build(ids []int) []Row {
    out := make([]Row, 0, len(ids))
    for _, id := range ids {
        out = append(out, Row{ID: id})
    }
    return out
}
```


---

## Buenas prácticas

1. Medir antes de tunear GOGC
2. sync.Pool para buffers grandes
3. Preallocate slices conocido cap
4. benchmem allocs/op
5. gctrace solo dev

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| GOGC=off prod | OOM eventual | Default o medido |
| sync.Pool todo | Complejidad | Solo hot alloc |
| Pointer heavy structs | GC scan cost | Value semantics |
| Ignore TotalAlloc | Leak lógico | Profile heap |

---

## Ejercicio guiado

1. benchmem antes/después sync.Pool en handler.
2. ReadMemStats bajo load.
3. Documenta allocs/op delta.
4. Cuándo NO usar Pool.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

GODEBUG=gctrace=1 análisis bajo k6 — documenta pausas STW.

---

## Recursos

- https://go.dev/doc/gc-guide
- https://pkg.go.dev/runtime
- https://go.dev/blog/ismmkeynote

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] MemStats interpretado
- [ ] Allocs reducidos medidos

**Siguiente:** [Día 79 — Escape analysis](../dia-04/dia-04.md)
