# Día 53 — Pipelines

**Módulo:** 04 Concurrencia | **Semana:** 11 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Construir pipelines multi-stage con channels entre etapas
- Aplicar patrones generator, map y reduce concurrentes
- Gestionar errores y cancelación a través del pipeline
- Relacionar con RxJS operators y NestJS streams

---

## Teoría

Un **pipeline** encadena etapas donde cada stage es una goroutine que lee de channel upstream y escribe downstream. El blog oficial de Go lo modela como assembly line: stage 1 genera, stage 2 transforma, stage 3 agrega. Channels transportan ownership de datos — no compartas slice mutable entre stages sin copiar.

Stage **generator**: `func gen(ctx context.Context, nums ...int) <-chan int` — goroutine interna envía y cierra al terminar. **Map**: `func sq(in <-chan int) <-chan int` lee, transforma, envía. **Fan-out** (día 4) replica consumo; pipeline lineal es un consumidor por stage.

Errores en pipelines: channel `errc chan error` paralelo a datos; primera goroutine que falla envía error y cancela context compartido. errgroup simplifica batches finitos. Para streams infinitos, supervisor goroutine merge errors. No mezcles panic recovery silencioso — propaga error al caller.

Backpressure natural: stage lento bloquea send upstream. Buffer entre stages suaviza picos pero aumenta latencia y memoria. Mide tiempo por stage con tracing — cuello de botella determina buffer óptimo.

Testing pipelines determinísticos: inputs finitos, close upstream, collect downstream con slice. Usa `go test -race`. Integration: pipeline HTTP download → parse → store con ctx timeout global.

Comparación NestJS: RxJS `pipe(map, filter, mergeMap)` es pipeline declarativo; Go es imperativo con channels — más verboso pero control fino sobre goroutines y memoria. Event sourcing projections a veces usan pipelines Kafka → process → store.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

---

## Comparación con TypeScript

RxJS `source.pipe(map, filter)` ≈ stages encadenados. NestJS microservice `@EventPattern` pipeline ≈ stage por handler. Node streams Transform ≈ stage map. Backpressure: RxJS `concatMap` vs buffered channel en Go.

---

## Ejemplos

### Ejemplo 1: Generator + map

```go
func gen(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            out <- n
        }
    }()
    return out
}

func sq(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * n
        }
    }()
    return out
}
```

### Ejemplo 2: Merge errors

```go
func stage(ctx context.Context, in <-chan Item) (<-chan Item, <-chan error) {
    out, errc := make(chan Item), make(chan error, 1)
    go func() {
        defer close(out)
        for item := range in {
            select {
            case <-ctx.Done():
                errc <- ctx.Err()
                return
            default:
                v, err := transform(item)
                if err != nil {
                    errc <- err
                    return
                }
                out <- v
            }
        }
    }()
    return out, errc
}
```

### Ejemplo 3: Pipeline main

```go
func main() {
    ctx := context.Background()
    nums := gen(1, 2, 3, 4, 5)
    squared := sq(nums)
    var sum int
    for n := range squared {
        sum += n
    }
    fmt.Println(sum) // 55
}
```


---

## Buenas prácticas

1. Cada stage cierra su output channel al terminar
2. Propaga context para cancelar todo el pipeline
3. Channel de errores con buffer 1 para no bloquear
4. Evita buffers grandes sin medición
5. Test con inputs finitos y -race

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Stage no cierra out | Leak goroutine | defer close(out) |
| Shared slice mutado | Data race | Copia o un owner |
| Error channel sin reader | Deadlock | Merge en supervisor |
| Pipeline infinito sin ctx | No shutdown | Context cancel |

---

## Ejercicio guiado

1. Pipeline: leer líneas archivo → parse CSV → filtrar válidos → contar.
2. Stage error cancela context.
3. Test sum/count esperado.
4. pprof goroutine count estable post-run.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Pipeline que ingesta URLs, descarga concurrente limitada (semáforo), parse HTML title, escribe CSV — todo cancelable.

---

## Recursos

- https://go.dev/blog/pipelines
- https://go.dev/tour/concurrency/3
- https://commandlinefanatic.com/cgi-bin/showarticle.cgi?article=art055

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Stages con close correcto
- [ ] Errores propagados

**Siguiente:** [Día 54 — Fan-in/out](../dia-04/dia-04.md)
