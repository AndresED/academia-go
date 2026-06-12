# Día 52 — Worker pools

**Módulo:** 04 Concurrencia | **Semana:** 11 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Diseñar worker pools con channels jobs/results y N goroutines fijas
- Aplicar backpressure con buffers acotados y semáforos
- Implementar graceful shutdown del pool con context
- Comparar con BullMQ workers y p-limit en NestJS

---

## Teoría

Un **worker pool** limita concurrencia: N goroutines consumen jobs desde `jobs := make(chan Job, queueSize)` y publican resultados en `results chan Result`. A diferencia de lanzar `go process(j)` sin límite, el pool protege CPU, conexiones DB y APIs externas. En NestJS, BullMQ con concurrency=N es el análogo operacional.

Dimensionamiento: `N` workers ≈ throughput deseado / latencia media por job, acotado por recursos (pool DB, rate limits). Buffer del channel de jobs absorbe picos breves; buffer infinito oculta backpressure y causa OOM. Prefiere rechazar (`select` + `default`) o bloquear al productor con timeout cuando la cola está llena.

**Semáforo** con channel buffered `sem := make(chan struct{}, N)`: adquire `sem <- struct{}{}` antes de trabajo, libera `<-sem` en defer. Útil cuando jobs no son homogéneos y no quieres goroutines permanentes. `golang.org/x/sync/semaphore` ofrece API weighted para límites dinámicos.

Shutdown graceful: cierra envío a `jobs` (`close(jobs)`), espera `WaitGroup` de workers activos, o cancela context y workers salen en `select` con `ctx.Done()`. Documenta si jobs en cola se descartan o drenan. En producción, expón métricas: queue depth, workers busy, jobs processed/sec.

Error handling: cada worker retorna error por channel dedicado o embebe en Result. errgroup no sustituye pool — combínalos: pool para throughput, errgroup para batch finito. Evita panic en worker — recover + log + metric, o deja que crash sea visible en dev con -race.

Testing: envía jobs conocidos, cierra jobs, verifica todos procesados. Test shutdown: cancel context, asegura que workers terminan en < timeout. Benchmark pool vs goroutine-per-job en workload CPU-bound para justificar N.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

BullMQ Worker `{ concurrency: 5 }` ≈ 5 goroutines en loop `for j := range jobs`. NestJS `@Process()` queue handlers ≈ worker pool por cola. p-limit npm ≈ semáforo channel. No hay pool en stdlib — patrón idiomático con channels.

---

## Ejemplos

### Ejemplo 1: Pool básico

```go
type Job struct{ ID int; Payload []byte }

func worker(id int, jobs <-chan Job, results chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()
    for j := range jobs {
        results <- len(j.Payload) // procesamiento
    }
}

func main() {
    jobs := make(chan Job, 100)
    results := make(chan int, 100)
    var wg sync.WaitGroup
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go worker(i, jobs, results, &wg)
    }
    // send jobs, close(jobs), wg.Wait(), close(results)
}
```

### Ejemplo 2: Semáforo

```go
sem := make(chan struct{}, 10)
for _, job := range batch {
    sem <- struct{}{}
    go func(j Job) {
        defer func() { <-sem }()
        process(j)
    }(job)
}
```

### Ejemplo 3: Shutdown con context

```go
func pool(ctx context.Context, jobs <-chan Job) error {
    g, ctx := errgroup.WithContext(ctx)
    for i := 0; i < 4; i++ {
        g.Go(func() error {
            for {
                select {
                case <-ctx.Done():
                    return ctx.Err()
                case j, ok := <-jobs:
                    if !ok {
                        return nil
                    }
                    if err := handle(j); err != nil {
                        return err
                    }
                }
            }
        })
    }
    return g.Wait()
}
```


---

## Buenas prácticas

1. Acota buffer de jobs según memoria aceptable
2. Cierra jobs solo desde el productor
3. WaitGroup o errgroup para esperar workers
4. Métricas de cola y latencia por job
5. Graceful shutdown documentado

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Goroutine por job ilimitada | OOM / rate limit | Pool con N fijo |
| close(jobs) dos veces | Panic | sync.Once o único owner |
| Result channel sin consumer | Deadlock | Goroutine drenando results |
| Workers sin ctx | No shutdown | Propaga context cancel |

---

## Ejercicio guiado

1. Pool 4 workers procesa JSON payloads (validar schema).
2. Queue size 50, métrica depth expuesta en /debug/vars.
3. SIGINT cancela context, drena o aborta según flag.
4. Benchmark 10k jobs pool vs unbounded.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Worker pool con prioridad: dos channels (high/low) y workers que prefieren high — simula colas NestJS priority.

---

## Recursos

- https://go.dev/blog/pipelines
- https://pkg.go.dev/golang.org/x/sync/semaphore
- https://pkg.go.dev/golang.org/x/sync/errgroup

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Pool con backpressure
- [ ] Shutdown graceful implementado

**Siguiente:** [Día 53 — Pipelines](../dia-03/dia-03.md)
