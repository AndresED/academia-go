# Día 51 — Context

**Módulo:** 04 Concurrencia | **Semana:** 11 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Propagar context.Context desde HTTP/gRPC hasta repositorios y clients
- Implementar cancelación en cascada con WithCancel y WithTimeout
- Almacenar valores request-scoped con WithValue de forma segura
- Comparar context de Go con AbortSignal y CLS en NestJS

---

## Teoría

El paquete **context** es el mecanismo estándar de Go para deadlines, cancelación y datos request-scoped. Un `context.Context` forma un árbol: cancelar el padre cancela todos los hijos. En servicios backend, el handler HTTP obtiene `ctx := r.Context()` y lo pasa a use cases, repos y clients externos — nunca uses `context.Background()` en el camino caliente de una petición real.

**WithTimeout** y **WithDeadline** encapsulan políticas SLA: `ctx, cancel := context.WithTimeout(parent, 2*time.Second); defer cancel()`. Si el cliente NestJS aborta con `AbortController`, tu handler Go debe dejar de trabajar cuando `ctx.Err()` sea `context.Canceled`. Esto evita queries PostgreSQL zombis y goroutines colgadas tras desconexiones.

**WithCancel** permite cancelación explícita desde lógica de negocio: un saga step fallido cancela operaciones paralelas en vuelo. Combina con `select` y `ctx.Done()` en loops de polling. No ignores el error de cancelación — retorna `ctx.Err()` al caller para mapear a 499/408 en HTTP según convención del API gateway.

**WithValue** transporta trazas (`trace_id`), tenant_id o user claims. Usa tipos privados como keys (`type ctxKey int; const traceKey ctxKey = iota`) para evitar colisiones entre paquetes. Nunca metas structs grandes ni interfaces con mutex en context — solo identificadores inmutables. En NestJS, `AsyncLocalStorage` o middleware de correlation id cumplen rol similar.

Patrones de producción: middleware que inyecta trace_id en context; repos que llaman `db.QueryContext(ctx, ...)` en lugar de `Query`; clients gRPC con `grpc.WaitForReady(false)` y deadline del context. Observabilidad: loguea `trace_id` desde context en cada línea estructurada con slog.

Anti-patterns: guardar context en struct de servicio singleton (memory leak de request data); pasar nil context (usa `context.TODO()` solo en main/tests); crear context.Background() por goroutine hija sin vínculo al padre — pierdes cancelación. Testea cancelación con `context.WithCancel` manual en table tests.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS `ExecutionContext` + interceptors timeout ≈ `context.WithTimeout`. `AbortSignal` en fetch ≈ `ctx.Done()`. CLS/ALS para request scope ≈ `context.WithValue`. No hay `@Timeout()` decorator nativo — lo implementas con middleware o wrapper. RxJS `takeUntil` ≈ select sobre ctx.Done().

---

## Ejemplos

### Ejemplo 1: WithTimeout en handler

```go
func (h *Handler) GetOrder(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
    defer cancel()
    order, err := h.uc.GetByID(ctx, r.PathValue("id"))
    if errors.Is(err, context.DeadlineExceeded) {
        http.Error(w, "timeout", http.StatusGatewayTimeout)
        return
    }
    json.NewEncoder(w).Encode(order)
}
```

### Ejemplo 2: WithValue trace id

```go
type ctxKey int
const traceKey ctxKey = 0

func WithTraceID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, traceKey, id)
}

func TraceFrom(ctx context.Context) string {
    v, _ := ctx.Value(traceKey).(string)
    return v
}
```

### Ejemplo 3: Select con Done

```go
func poll(ctx context.Context, ch <-chan Event) error {
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case ev, ok := <-ch:
            if !ok {
                return nil
            }
            if err := handle(ev); err != nil {
                return err
            }
        }
    }
}
```


---

## Buenas prácticas

1. Propaga ctx como primer parámetro en toda la pila
2. Siempre defer cancel() tras WithTimeout/WithCancel
3. Keys de WithValue tipadas y no exportadas
4. Usa QueryContext/ExecContext en DB
5. Mapea DeadlineExceeded y Canceled a HTTP apropiados

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Query sin context | DB sigue tras abort cliente | QueryContext con r.Context() |
| Context en struct global | Leak de request data | Pasar ctx por función |
| WithValue con struct grande | GC pressure | Solo IDs inmutables |
| Olvidar defer cancel | Timer leak | defer cancel() inmediato |

---

## Ejercicio guiado

1. Middleware slog que lee trace_id de header y lo pone en context.
2. Repo GetUser usa QueryContext(ctx).
3. Test: cancel context mid-query — verifica error Canceled.
4. Handler retorna 504 en DeadlineExceeded.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa wrapper HTTP client que propaga context + trace headers a downstream y cancela body read en ctx.Done().

---

## Recursos

- https://pkg.go.dev/context
- https://go.dev/blog/context
- https://go.dev/doc/effective_go#context

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Context propagado a repos
- [ ] Cancelación testeada

**Siguiente:** [Día 52 — Worker pools](../dia-02/dia-02.md)
