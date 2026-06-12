# Día 15 — Benchmarks intro

**Módulo:** 01 Fundamentos | **Semana:** 3 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Escribir benchmarks con `func BenchmarkXxx(b *testing.B)`
- Interpretar ns/op, allocs/op y memoria
- Comparar implementaciones con benchstat
- Evitar optimizaciones engañosas en microbenchmarks

---

## Teoría

Go integra **benchmarks** en el mismo `testing` package: `func BenchmarkHash(b *testing.B) { for b.Loop() { ... } }` (Go 1.22+ `b.Loop()` reemplaza `for i := 0; i < b.N; i++`). Ejecuta con `go test -bench=. -benchmem ./...`. Output muestra ns/op y allocs/op — métricas clave para hot paths en APIs de alto QPS.

El benchmark runner ajusta **b.N** automáticamente hasta duración estable. Reset timer con `b.ResetTimer()` después de setup pesado. `b.ReportAllocs()` incluye stats de memoria. Para backend, bench útil en serializers JSON, validadores, mappers domain↔DTO, crypto — no en I/O de red (usa load tests K6).

**benchstat** (golang.org/x/perf/cmd/benchstat) compara runs antes/después de optimización con significancia estadística. Workflow: guardar baseline `bench.old`, cambiar código, `bench.new`, `benchstat old new`. En PRs de performance, adjunta diff benchstat.

Trampas comunes: compiler **elimina código** no usado — asigna resultado a `sink` package-level. Benchmark en debug vs release — siempre `-count=5` mínimo. CPU throttling en laptop distorsiona — CI Linux consistente. No micro-optimices sin profile (semana 16 pprof).

Benchmarks de **comparación**: `b.Run("jsoniter", func(b *testing.B){...})` sub-benchmarks. Compara stdlib `encoding/json` vs `json/v2` experimental. Para DB, bench con testcontainers es integration — separa de unit bench.

Cultura de equipo: bench en domain crítico (pricing, auth token parse), no en todo. Guarda thresholds en CI opcional (`-benchtime=100ms`) — flaky si hardware varía. Documenta en README cómo reproducir.

Integración con profiling posterior: anota benchmarks baseline en repo (`docs/perf/baseline.txt`) para comparar en semana 16 con pprof. En Nest/Node sueles usar clinic.js o autocannon externo; en Go el benchmark es first-class en el mismo `go test`, lo que reduce fricción para optimizar serializers y validadores en el hot path del API gateway.

Regresión de performance: opcionalmente falla CI si benchstat empeora >10% en packages críticos — guarda artifacts `bench.txt` por commit. Documenta hardware de referencia (2 vCPU Linux) para evitar falsos positivos entre Mac ARM y runners GitHub.

---

## Comparación con TypeScript

No Jest benchmark built-in — `go test -bench`. `@Benchmark` no existe. Performance testing TS suele ser externo (autocannon). ns/op ≈ tiempo por operación. Vitest bench experimental ≠ maduro Go bench.

---

## Ejemplos

### Ejemplo 1: Benchmark básico

```go
func BenchmarkParseSKU(b *testing.B) {
    s := "ABC-12345"
    b.ReportAllocs()
    for b.Loop() {
        _, _ = ParseSKU(s)
    }
}
```

### Ejemplo 2: Sub-benchmark

```go
func BenchmarkMarshal(b *testing.B) {
    u := User{ID: 1, Email: "a@b.co"}
    b.Run("stdlib", func(b *testing.B) {
        for b.Loop() {
            json.Marshal(u)
        }
    })
}
```

### Ejemplo 3: Setup reset

```go
func BenchmarkWithSetup(b *testing.B) {
    data := loadLargeFixture()
    b.ResetTimer()
    for b.Loop() {
        Process(data)
    }
}
```


---

## Buenas prácticas

1. b.ReportAllocs en serializers y alloc-heavy code
2. ResetTimer después de setup
3. Usa b.Loop() (Go 1.22+) para loops bench
4. Compara con benchstat, no una sola corrida
5. Bench domain puro — I/O en load tests separados

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Resultado optimizado away | Compiler dead code | Asigna a variable global sink |
| Una sola iteración N | Resultado ruidoso | -count=5 mínimo |
| Bench incluye setup en loop | Medición incorrecta | ResetTimer |
| Concluir de microbench en dev laptop | Hardware variable | CI o benchstat |

---

## Ejercicio guiado

1. Benchmark `ValidatePassword` vs versión regex.
2. `-bench=. -benchmem` — anota ns/op y allocs.
3. Sub-benchmark 3 tamaños password.
4. README sección Performance con comando reproducir.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Compara marshal JSON struct con tags vs map[string]any — benchstat y conclusión escrita.

---

## Recursos

- https://go.dev/doc/tutorial/add-a-test-benchmark
- https://pkg.go.dev/testing#Benchmark
- https://pkg.go.dev/golang.org/x/perf/cmd/benchstat

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Ejecuté bench con -benchmem
- [ ] Interpreté allocs/op

**Siguiente:** [Día 16 — I/O archivos](../../semana-04/dia-01/dia-01.md)
