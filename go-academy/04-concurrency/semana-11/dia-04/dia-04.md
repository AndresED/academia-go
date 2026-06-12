# Día 54 — Fan-in/out

**Módulo:** 04 Concurrencia | **Semana:** 11 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar fan-out: múltiples workers leen mismo channel
- Implementar fan-in: merge de múltiples channels a uno
- Balancear carga y evitar starvation en workers
- Comparar con Kafka consumer groups y NestJS @EventPattern múltiple

---

## Teoría

**Fan-out** distribuye trabajo: un channel `in` alimenta M workers idénticos que compiten por mensajes — Go garante que cada valor llega a un solo worker. Aumenta throughput CPU-bound cuando un stage es cuello de botella. Cuidado con orden: fan-out destruye ordering unless usas partition key.

**Fan-in** consolida resultados: función `merge(channels ...<-chan T) <-chan T` con goroutine por input + `sync.WaitGroup`, cierra output cuando todos inputs cerrados. Variante: `select` loop multiplexa hasta todos nil. Es el patrón inverso al fan-out post-map paralelo.

Orquestación típica: gen → fan-out workers → fan-in results → aggregate. Context cancela todas las goroutines. Para N sources hot, fan-in con select justo; para muchos channels, considera librerías o patrón bridge.

Load balancing: workers homogéneos compiten fair; work stealing no es built-in — sharding manual por hash(key)%N si necesitas affinity. Kafka consumer group ≈ fan-out con partitions; NATS queue group similar.

Errores: primer error cancela context; fan-in debe drenar inputs parcialmente o riesgo deadlock si worker bloqueado en send. Usa buffered err channel o errgroup per stage.

Observabilidad: métrica por worker (jobs handled), detectar starvation si un worker lento retiene partition. En NestJS horizontal scaling con múltiples instancias consumiendo cola ≈ fan-out a nivel infra; fan-in es aggregator service o reduce step.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

---

## Comparación con TypeScript

Kafka partitions + consumer group ≈ fan-out con ordering por key. NestJS múltiples `@Processor()` instancias ≈ workers. RxJS mergeAll ≈ fan-in. GraphQL federation no es fan-in — pero BFF agregando REST sí.

---

## Ejemplos

### Ejemplo 1: Fan-out workers

```go
func fanOut(in <-chan Job, workers int) []<-chan Result {
    outs := make([]<-chan Result, workers)
    for i := 0; i < workers; i++ {
        out := make(chan Result)
        outs[i] = out
        go func() {
            defer close(out)
            for j := range in {
                out <- process(j)
            }
        }()
    }
    return outs
}
```

### Ejemplo 2: Fan-in merge

```go
func fanIn[T any](ctx context.Context, ins ...<-chan T) <-chan T {
    out := make(chan T)
    var wg sync.WaitGroup
    mux := func(c <-chan T) {
        defer wg.Done()
        for v := range c {
            select {
            case out <- v:
            case <-ctx.Done():
                return
            }
        }
    }
    wg.Add(len(ins))
    for _, c := range ins {
        go mux(c)
    }
    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}
```

### Ejemplo 3: Pipeline completo

```go
in := genJobs()
// fan-out implicit: multiple readers need tee or distribute
workers := fanOut(in, 8)
merged := fanIn(context.Background(), workers...)
for r := range merged {
    store(r)
}
```


---

## Buenas prácticas

1. Documenta si necesitas ordering
2. Fan-in cierra out tras WaitGroup
3. Context cancel en select de merge
4. Evita fan-out sin límite de workers
5. Métricas por worker

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Fan-in sin WaitGroup | Premature close out | WaitGroup antes close |
| Block on send fan-in | Deadlock | Buffer o ctx cancel |
| Multiple close out | Panic | Single closer goroutine |
| Fan-out compitiendo y orden | Bug lógico | Partition por key |

---

## Ejercicio guiado

1. Fan-out 8 workers procesan hashes SHA256 de strings.
2. Fan-in merge tiempos, calcula p50/p99.
3. Cancel mid-run — verifica goroutines exit.
4. Compare throughput 1 vs 8 workers.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa tee channel: un input, dos outputs (audit log + process) sin duplicar lectura destructiva.

---

## Recursos

- https://go.dev/blog/pipelines
- https://www.youtube.com/watch?v=yQ6m6HQ5eAI
- https://pkg.go.dev/golang.org/x/sync/errgroup

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Fan-out/fan-in correctos
- [ ] Cancelación en merge

**Siguiente:** [Día 55 — Lab Worker Eventos](../dia-05/dia-05.md)
