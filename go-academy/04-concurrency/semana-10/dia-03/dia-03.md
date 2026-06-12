# Día 48 — Select

**Módulo:** 04 Concurrencia | **Semana:** 10 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Multiplexar operaciones con select sobre múltiples channels
- Implementar timeouts y cancelación con select + time.After
- Usar default para operaciones non-blocking
- Combinar select con context.Done en servicios

---

## Teoría

**select** es switch para channels: bloquea hasta que un case pueda proceder; si varios listos, elige pseudo-aleatorio. Sintaxis: `select { case v := <-ch1: ... case ch2 <- x: ... default: ... }`. Es la herramienta central para timeouts, heartbeats y shutdown graceful en servicios Go.

**Timeout pattern**: `select { case res := <-result: return res; case <-time.After(5*time.Second): return ErrTimeout }`. Mejor con `context.WithTimeout` — idioma moderno unifica cancelación (día W11). `time.After` crea timer no reusable — en loops hot usa `time.NewTimer` y Stop.

**default** hace select non-blocking — útil polling o drain sin bloquear. Cuidado busy-loop CPU si default sin sleep en spin. Prefer blocking select en servers; default en event loops acotados.

Combinar **context.Done()** en select cancela operación larga: `case <-ctx.Done(): return ctx.Err()`. Propaga desde HTTP request context a DB queries y RPC. En NestJS `AbortSignal` en fetch; en Go `r.Context()` es estándar.

select con nil channel deshabilita case — patrón para pausar stages dinámicamente. Empty select `select{}` bloquea forever — hack para bloquear main en libs, raramente en app code.

Testing select: controla timing con channels manuales, evita time.After en unit tests — inyecta clock o channel de tick fake. Integration tests pueden usar timeouts reales cortos.

`select` con `default` solo cuando polling es intencional — sino consume CPU. Combina `ctx.Done()` en todo select de larga duración.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Promise.race([p1,p2]) ≈ select sobre result channels. NestJS timeout interceptor ≈ context.WithTimeout. RxJS race() similar. default case ≈ polling no bloqueante — no hay equivalente directo en async/await.

---

## Ejemplos

### Ejemplo 1: Timeout

```go
func fetchWithTimeout(ctx context.Context) error {
    ch := make(chan error, 1)
    go func() { ch <- doWork() }()
    select {
    case err := <-ch:
        return err
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

### Ejemplo 2: Multiplex

```go
select {
case msg := <-msgs:
    fmt.Println("msg", msg)
case err := <-errs:
    fmt.Println("err", err)
}
```

### Ejemplo 3: Non-blocking default

```go
select {
case v := <-ch:
    fmt.Println(v)
default:
    fmt.Println("no data")
}
```


---

## Buenas prácticas

1. Usa context.WithTimeout en lugar de time.After suelto
2. Siempre maneja ctx.Done() en IO largo
3. Stop timers con NewTimer + defer Stop
4. Evita busy loops con default sin backoff
5. Documenta qué case tiene prioridad en shutdown

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| time.After leak en loop | Timers acumulados | NewTimer reusable |
| Olvidar ctx en select | Requests zombies | Propaga r.Context() |
| Select sin case salida | Deadlock | Añade Done o timeout |
| Default spin 100% CPU | Hot loop | Sleep o blocking |

---

## Ejercicio guiado

1. HTTP client wrapper con timeout por request.
2. select entre respuesta y ctx.Done().
3. Test cancelación con context cancel manual.
4. Métricas: cuenta timeouts.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Servidor que en shutdown espera con select: SIGINT, inflight requests, max wait 30s.

---

## Recursos

- https://go.dev/tour/concurrency/5
- https://go.dev/ref/spec#Select_statements
- https://pkg.go.dev/context

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Select con context
- [ ] Timeouts sin leak

**Siguiente:** [Día 49 — Mutex y WaitGroup](../dia-04/dia-04.md)
