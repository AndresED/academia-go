# Día 46 — Goroutines

**Módulo:** 04 Concurrencia | **Semana:** 10 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Lanzar goroutines con go y comprender el modelo M:N del scheduler
- Coordinar finalización con channels, WaitGroup o context
- Evitar goroutine leaks por bloqueos sin consumidor
- Comparar goroutines con async/await y workers en NestJS/Node

---

## Teoría

Las **goroutines** son unidades de ejecución concurrente gestionadas por el runtime de Go: se crean con `go f()` y cuestan pocos KB de stack inicial (crece dinámicamente). El scheduler multiplexa miles de goroutines sobre pocos threads del OS (modelo M:N). En NestJS cada request HTTP ya es concurrente vía el thread pool de Node o workers; en Go tú decides explícitamente qué trabajo va en background.

Una goroutine **no retorna valor** al caller — comunica resultados via channels, callbacks o shared state protegido. `main` no espera goroutines automáticamente: si main termina, el proceso muere aunque queden goroutines pendientes. Patrón obligatorio: `sync.WaitGroup`, channel de done, o `errgroup` para esperar batch de tareas.

**Goroutine leaks** ocurren cuando una goroutine bloquea enviando a channel sin receptor, o esperando condición que nunca llega. Señales: memoria creciente, handles abiertos, pprof muestra goroutines acumuladas. Prevención: context con timeout, buffers acotados, supervisión con métricas `runtime.NumGoroutine()`.

Closures capturan variables del scope — desde Go 1.22 cada iteración de loop tiene variable propia, pero en código legacy `go func(){ fmt.Println(i) }()` dentro de `for i := range` era bug clásico. Pasa parámetros explícitos al closure: `go func(id int){ ... }(i)`.

No hay pool global de goroutines como worker pool fijo — el runtime crea según demanda. Para trabajo CPU-bound, `GOMAXPROCS` (default `runtime.NumCPU()`) limita threads paralelos. I/O-bound beneficia de muchas goroutines bloqueadas en syscalls sin consumir thread OS.

Testing: `-race` en CI detecta data races; tests de concurrencia usan channels sincronizados o `sync.WaitGroup`. Evita `time.Sleep` arbitrario — usa `select` con timeout o sincronización explícita. En handlers HTTP, delega trabajo pesado a goroutine con límites (semaphore, queue) para no saturar.

Perfil goroutines en staging con `/debug/pprof/goroutine` antes de producción. Alerta si count crece monótonamente — señal de leak.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

TS `async function()` retorna Promise awaitable; Go `go func()` fire-and-forget sin await nativo. NestJS `@Injectable` singleton + async handlers ≈ goroutines por request implícitas. Worker threads Node ≈ OS threads; goroutines son más baratas. No hay Promise.all — usa errgroup o WaitGroup + channels.

---

## Ejemplos

### Ejemplo 1: Goroutine básica

```go
func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done()
    fmt.Println("worker", id)
}

func main() {
    var wg sync.WaitGroup
    for i := 0; i < 3; i++ {
        wg.Add(1)
        go worker(i, &wg)
    }
    wg.Wait()
}
```

### Ejemplo 2: Closure con parámetro

```go
func main() {
    for i := 0; i < 3; i++ {
        go func(n int) {
            fmt.Println(n)
        }(i)
    }
    time.Sleep(100 * time.Millisecond)
}
```

### Ejemplo 3: errgroup

```go
import "golang.org/x/sync/errgroup"

func main() {
    g, ctx := errgroup.WithContext(context.Background())
    g.Go(func() error { return fetch(ctx, "a") })
    g.Go(func() error { return fetch(ctx, "b") })
    if err := g.Wait(); err != nil {
        log.Fatal(err)
    }
}
```


---

## Buenas prácticas

1. Siempre define cómo esperarás o cancelarás goroutines lanzadas
2. Pasa parámetros a closures, no captures de loop variables
3. Usa errgroup para batches con cancelación en primer error
4. Monitorea goroutine count en producción
5. Limita concurrencia en trabajo pesado con semáforos

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Goroutine leak | Channel send sin receptor | Context cancel o buffer + consumer |
| main exit prematuro | go func sin Wait | WaitGroup o channel done |
| Race en shared vars | Sin mutex | Mutex, channel o atomic |
| Sleep en tests | Flaky | Sincronización explícita |

---

## Ejercicio guiado

1. Servicio que descarga 5 URLs en paralelo con errgroup.
2. Cancela todo si una falla (WithContext).
3. Loguea duración total.
4. Test con httptest.Server mock.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa pool de N workers procesando jobs desde channel con graceful shutdown en SIGINT.

---

## Recursos

- https://go.dev/tour/concurrency/1
- https://go.dev/doc/effective_go#goroutines
- https://pkg.go.dev/golang.org/x/sync/errgroup

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Sin goroutine leaks
- [ ] Uso WaitGroup o errgroup

**Siguiente:** [Día 47 — Channels](../dia-02/dia-02.md)
