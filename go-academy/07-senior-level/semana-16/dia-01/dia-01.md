# Día 76 — Benchmarking

**Módulo:** 07 Senior Level | **Semana:** 16 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Escribir benchmarks con testing.B y reportar ns/op
- Comparar implementaciones y detectar regresiones
- Usar benchstat para análisis estadístico
- Comparar con benchmarking Jest/NestJS

---

## Teoría

Go **benchmarks** viven en `*_test.go`: `func BenchmarkFoo(b *testing.B) { for b.Loop() { Foo() } }` (Go 1.22+ `b.Loop()`). `go test -bench=. -benchmem` reporta ns/op, allocs/op — crítico para hot paths.

Diseño benchmark: setup fuera loop, reset timer `b.ResetTimer()`, evita I/O red/DB — benchmark unitario de lógica pura. Integration benchmarks separados opcionales.

**benchstat** compara dos runs: `go test -bench=. -count=10 > old.txt`, cambio código, `new.txt`, `benchstat old.txt new.txt` — detecta regresiones estadísticamente significativas.

CI: benchmark opcional en main con threshold alert — no bloquea PR salvo regresión >X%. Store results benchmark-action GitHub.

NestJS: Jest no es benchmark runtime — usa k6/artillery para HTTP. Go bench mide función; k6 mide sistema.

Interpretación: menor ns/op mejor; allocs/op impacta GC — optimiza ambos.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

Jest performance tests limitados. Go testing.B nativo. k6 load test semana testing-backend rule ↔ complementa bench micro.

---

## Ejemplos

### Ejemplo 1: Benchmark básico

```go
func BenchmarkParseUUID(b *testing.B) {
    s := "550e8400-e29b-41d4-a716-446655440000"
    b.ReportAllocs()
    for b.Loop() {
        _, _ = ParseUUID(s)
    }
}
```

### Ejemplo 2: benchmem

```go
// go test -bench=BenchmarkParseUUID -benchmem
// BenchmarkParseUUID-8   5000000   245 ns/op   48 B/op   1 allocs/op
```

### Ejemplo 3: Table bench

```go
func BenchmarkMarshal(b *testing.B) {
    cases := []struct{ name string; v any }{
        {"small", smallDTO{}},
        {"large", largeDTO{}},
    }
    for _, tc := range cases {
        b.Run(tc.name, func(b *testing.B) {
            for b.Loop() {
                json.Marshal(tc.v)
            }
        })
    }
}
```


---

## Buenas prácticas

1. ReportAllocs en hot paths
2. b.Loop() idiomatic Go 1.22+
3. benchstat antes/después cambio
4. Sin I/O en micro bench
5. CI almacena trend opcional

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Bench con DB | Ruido alto | Mock o mem |
| Un solo run | Variance ignora | count=10+ benchstat |
| Optimizar sin bench | Guess | Medir primero |
| Compare diferentes inputs | Un bench | b.Run sub-benchmarks |

---

## Ejercicio guiado

1. Benchmark JSON marshal struct proyecto.
2. Optimiza un campo (punteros vs value).
3. benchstat demuestra mejora.
4. Documenta en README.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Benchmark HTTP handler con httptest y reportar allocs por request.

---

## Recursos

- https://pkg.go.dev/testing#B
- https://pkg.go.dev/golang.org/x/perf/cmd/benchstat
- https://go.dev/wiki/Performance

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Benchmark con -benchmem
- [ ] benchstat comparación

**Siguiente:** [Día 77 — pprof](../dia-02/dia-02.md)
