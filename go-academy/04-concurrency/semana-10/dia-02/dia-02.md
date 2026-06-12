# Día 47 — Channels

**Módulo:** 04 Concurrencia | **Semana:** 10 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Usar channels para comunicación y sincronización entre goroutines
- Diferenciar channels buffered vs unbuffered
- Aplicar patrones sender/receiver y pipeline básico
- Cerrar channels correctamente y detectar cierre con comma-ok

---

## Teoría

Los **channels** son el mecanismo idiomático de Go para comunicar valores entre goroutines: `ch := make(chan T)` unbuffered bloquea hasta que receptor esté listo — sincronización + transferencia. `make(chan T, n)` buffered permite n envíos sin bloquear. Slogan: *don't communicate by sharing memory; share memory by communicating*.

Operaciones: `ch <- v` send, `v := <-ch` receive. **Cerrar** solo el sender con `close(ch)` — receivers obtienen zero value y `ok=false` en `v, ok := <-ch`. Enviar a channel cerrado panic. Múltiples senders: usa `sync.WaitGroup` + un closer dedicado o `context` para señalizar stop.

Channels como **señalización**: `done := make(chan struct{})` sin payload — patrón común para shutdown. `select` (día 3) multiplexa channels. Fan-out/fan-in (semana 11) escala pipelines. En NestJS EventEmitter o RxJS subjects son análogos conceptuales; channels son tipados y compile-time safe.

Nil channel bloquea forever en send/receive — útil intencionalmente en select para deshabilitar case. Olvidar inicializar `var ch chan int` causa deadlock al usar. Siempre `make` o recibe channel de factory.

Anti-patterns: channel de todo el mundo (global), buffers gigantes que ocultan backpressure, usar channel cuando mutex bastaría para contador simple. Regla: channel para ownership transfer y coordinación; mutex para estado compartido corto.

Testing channels: timeouts con `select` + `time.After`, o context. En producción, métricas de channel depth si expones wrapper. Integra con worker pools: jobs chan, results chan, error propagation via errgroup.

Dirección de channel documenta diseño: solo sender cierra; múltiples receivers requieren fan-out. Usa `context` para cancelar receivers en shutdown.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

RxJS Observable/Subject ≈ channel stream (sin operators rich). NestJS EventEmitter2 fire-and-forget ≈ unbuffered send. Buffered channel ≈ queue con capacidad fija. async channel no existe — bloqueo es feature para backpressure.

---

## Ejemplos

### Ejemplo 1: Unbuffered sync

```go
func main() {
    ch := make(chan string)
    go func() { ch <- "hola" }()
    msg := <-ch
    fmt.Println(msg)
}
```

### Ejemplo 2: Buffered

```go
func main() {
    ch := make(chan int, 2)
    ch <- 1
    ch <- 2
    fmt.Println(<-ch, <-ch)
}
```

### Ejemplo 3: Detectar close

```go
func drain(ch <-chan int) {
    for v := range ch {
        fmt.Println(v)
    }
}
```


---

## Buenas prácticas

1. El sender cierra el channel, no el receiver
2. Usa range para drenar hasta close
3. Buffer size justificado por backpressure real
4. Documenta quién cierra en pipelines multi-stage
5. Prefer channels para transferir ownership de datos

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Send en closed chan | Panic | Solo sender cierra; sync.Once |
| Deadlock unbuffered | Sin goroutine pareja | Asegura receiver concurrente |
| Leak sin drain | Sender bloqueado | Consumer o cancel context |
| Mutex + channel redundante | Complejidad | Elige un mecanismo |

---

## Ejercicio guiado

1. Pipeline: genera números 1-10, filtra pares, suma.
2. Channels entre stages, close al final.
3. Test que suma esperada es 30.
4. Añade stage con error — cancela pipeline.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa rate limiter con channel de tokens y ticker refill.

---

## Recursos

- https://go.dev/tour/concurrency/2
- https://go.dev/doc/effective_go#channels
- https://go.dev/blog/pipelines

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Buffered vs unbuffered claro
- [ ] Cierre channels correcto

**Siguiente:** [Día 48 — Select](../dia-03/dia-03.md)
