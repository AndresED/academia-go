# Día 50 — Race detector

**Módulo:** 04 Concurrencia | **Semana:** 10 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Ejecutar y interpretar el race detector con go test -race
- Identificar data races comunes en código concurrente
- Integrar -race en CI y políticas de merge
- Distinguir data race de deadlock y lógica incorrecta

---

## Teoría

El **race detector** de Go instrumenta memoria en runtime y reporta accesos concurrentes sin sincronización apropiada. Ejecuta con `go test -race ./...` o `go run -race`. Overhead 5-10x CPU y 2x memoria — solo dev/CI, nunca producción habitual.

Un **data race** ocurre cuando dos goroutines acceden misma variable, al menos una escribe, sin happens-before entre ellas. Resultado undefined — bugs intermitentes imposibles de reproducir. Mutex, channel send/receive, atomic operan sincronización válida.

Reporte race: stack traces de ambas goroutines, variable y archivo. Fix típico: mutex, channel, o pasar ownership sin shared mutable state. **atomic** package para contadores simples — más rápido que mutex pero API limitada.

CI policy: branch protection requiere `-race` green. Flaky tests con race a veces revelan bug real — no deshabilites sin fix. Integration tests con DB también bajo -race.

Race detector no detecta: deadlocks (usa timeouts), logic bugs sin concurrent unsync access, races en código assembly/CGO sin anotaciones. Complementa con review y linters (`go vet -copylocks`).

Cultura equipo NestJS→Go: en TS single-thread menos races en memoria; en Go cada shared map es sospechoso. Code review checklist: ¿quién protege este campo? ¿channel o mutex? ¿-race en PR?

CI obligatorio: `go test -race ./...` en paquetes con concurrencia. Race detector ~10x más lento — corre en pipeline, no en cada save local si molesta.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

TS races raras en single-thread JS; SharedArrayBuffer + Atomics son excepción. Jest no tiene race detector built-in. Go -race es gold standard — equivalente a ThreadSanitizer en C++. ESLint no sustituye.

---

## Ejemplos

### Ejemplo 1: Race intencional

```go
var n int
go func() { n++ }()
go func() { n++ }()
// go test -race falla
```

### Ejemplo 2: Fix con mutex

```go
var (
    mu sync.Mutex
    n  int
)
go func() { mu.Lock(); n++; mu.Unlock() }()
```

### Ejemplo 3: atomic

```go
import "sync/atomic"
var n int64
atomic.AddInt64(&n, 1)
```


---

## Buenas prácticas

1. go test -race en cada PR
2. Fix races antes de merge — no skip
3. atomic solo para casos simples documentados
4. Educa equipo en reportes race detector
5. Combina con mutex/channel idiomático

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Deshabilitar -race lento | Bugs en prod | CI paralelo, cache |
| atomic para structs | No atómico compuesto | Mutex o careful design |
| False confidence sin race | Logic bugs quedan | Tests + review |
| Race en init() | Orden package init | Evita init concurrente |

---

## Ejercicio guiado

1. Escribe test que falla -race con map concurrente.
2. Corrige con mutex y RWMutex variantes.
3. Añade job Makefile `make test-race`.
4. Documenta en README política CI.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Audita proyecto existente con -race, abre issues por cada race encontrada con fix propuesto.

---

## Recursos

- https://go.dev/doc/articles/race_detector
- https://go.dev/blog/race-detector
- https://pkg.go.dev/sync/atomic

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] CI con -race
- [ ] Entiendo reportes race

**Siguiente:** [Día 51 — Context](../../semana-11/dia-01/dia-01.md)
