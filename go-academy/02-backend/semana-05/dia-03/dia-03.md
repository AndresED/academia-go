# Día 23 — Middleware

**Módulo:** 02 Backend | **Semana:** 5 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar middleware como wrappers de http.Handler
- Encadenar logging, recovery, request ID y auth en orden correcto
- Compartir valores request-scoped con context.Context
- Equivaler middleware Go con guards/interceptors de NestJS

---

## Teoría

**Middleware** en net/http es una función `func(http.Handler) http.Handler` que envuelve el siguiente handler. Ejecuta código antes y/o después de `ServeHTTP` del inner handler. No hay framework magic — composición explícita: `handler = logging(recovery(auth(mux)))`. Orden importa: recovery outermost captura panics de todo el chain.

**Logging middleware** registra método, path, status, duración, request ID. Usa `time.Since(start)` en defer después de `next.ServeHTTP(w, r)`. Wrap ResponseWriter con tipo que capture status code — el `WriteHeader` default es 200 si nunca se llama explícitamente. Structured logging con `log/slog` (semana 9) reemplaza `log.Printf` en producción.

**Recovery middleware** defer + recover() convierte panic en 500 JSON — evita caída del proceso entero. Loguea stack con `debug.Stack()` sin exponer al cliente. En NestJS `@Catch()` global hace rol similar; aquí es responsabilidad explícita del middleware chain.

**Context values** transportan request ID, user claims, tenant: `ctx := context.WithValue(r.Context(), key, val)` y `r = r.WithContext(ctx)`. Claves privadas tipo `type ctxKey int` evitan colisiones. No abuses context como bag genérico — solo datos request-scoped inmutables.

Middleware por ruta vs global: chi `r.Use(mw)` aplica a subtree; mux stdlib requiere wrap manual por handler o grupo. Auth middleware retorna 401 antes de llegar al handler — fail fast. CORS middleware responde OPTIONS y setea headers Allow-Origin.

Testing middleware: pasa `httptest.NewRecorder` y stub `http.Handler` que verifica context values o headers. Table-driven tests para orden de ejecución y status codes en error paths.

Encadena middleware: logging → recovery → auth → handler. Recovery captura panic y retorna 500 sin tumbar proceso — crítico en Go donde panic en goroutine de request debe manejarse. NestJS `APP_FILTER` y guards ≈ middleware + auth.

Middleware debe ser idempotente y rápido; I/O pesado no pertenece aquí. Propaga context enriquecido (trace, user) vía `r.WithContext(ctx)`.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest `@UseGuards(AuthGuard)` + `@Injectable()` interceptor ≈ `r.Use(auth, logging)`. `ExecutionContext` ≈ `r.Context()` con values. Global exception filter ≈ recovery middleware. Middleware order en Nest Module imports ≈ orden de wrap en Go.

---

## Ejemplos

### Ejemplo 1: Middleware chain

```go
func chain(h http.Handler, mws ...func(http.Handler) http.Handler) http.Handler {
    for i := len(mws) - 1; i >= 0; i-- {
        h = mws[i](h)
    }
    return h
}

handler := chain(mux, logging, recovery, requestID)
```

### Ejemplo 2: Logging middleware

```go
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rw := &statusWriter{ResponseWriter: w, status: 200}
        next.ServeHTTP(rw, r)
        slog.Info("request", "method", r.Method, "path", r.URL.Path,
            "status", rw.status, "ms", time.Since(start).Milliseconds())
    })
}
```

### Ejemplo 3: Recovery

```go
func recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                slog.Error("panic", "err", rec, "stack", string(debug.Stack()))
                http.Error(w, "internal error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```


---

## Buenas prácticas

1. Recovery como middleware más externo
2. Request ID en context para trazas correlacionadas
3. No loguear bodies con PII/tokens
4. ResponseWriter wrapper para status real
5. Middleware puro sin estado global mutable

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Orden middleware invertido | Recovery no captura | Wrap de afuera hacia adentro |
| Context key string pública | Colisiones | Tipo privado ctxKey |
| Panic sin recovery | Proceso cae | defer recover en chain |
| Logging antes auth | Logs sin user | Auth antes de audit si aplica |

---

## Ejercicio guiado

1. Implementa logging, recovery, requestID middleware.
2. statusWriter captura HTTP status.
3. Propaga request ID en context y header X-Request-ID.
4. Test que panic retorna 500 sin crash.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade middleware rate limit token bucket por IP con sync.Map y cleanup TTL.

---

## Recursos

- https://pkg.go.dev/net/http#Handler
- https://github.com/go-chi/chi#middleware
- https://go.dev/blog/context

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Chain middleware orden correcto
- [ ] Context request-scoped

**Siguiente:** [Día 24 — Request y Response](../dia-04/dia-04.md)
