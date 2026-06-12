# Día 29 — Errores HTTP

**Módulo:** 02 Backend | **Semana:** 6 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir jerarquía de errores de dominio mapeables a HTTP status
- Centralizar error handling en middleware Gin
- Evitar filtrar detalles internos en respuestas 5xx
- Aplicar patrón similar a exception filters NestJS

---

## Teoría

En APIs Go production, **errores tipados** en dominio: `var ErrNotFound = errors.New("not found")` o sentinel + `fmt.Errorf("%w", ErrNotFound)`. Service retorna `(T, error)` — handler traduce a HTTP. NestJS HttpException con status code — Go no tiene excepciones; mapping explícito con `switch errors.Is`.

**Error response schema** consistente: `{ "error": { "code": "USER_NOT_FOUND", "message": "..." } }`. Code machine-readable para clients; message human-readable (i18n futuro). 404 Not Found, 409 Conflict (duplicate email), 422 Unprocessable (business rule), 401/403 auth.

Middleware error opcional: handlers llaman `c.Error(err)` y middleware final serializa — pattern gin contrib. Más común: helper `respondError(c, err)` en handler package. **c.AbortWithStatusJSON** detiene chain tras error.

Logging vs response: loguea error completo con stack wrapped (`fmt.Errorf("get user: %w", err)`) en servidor; cliente recibe mensaje genérico en 500. Nunca expongas `pq:` SQL errors al client — security + UX.

Wrapping errors: Go 1.13+ `%w` permite `errors.Is/As` — preserva causa. Domain errors no deben importar net/http — mapping solo en transport layer (handler/middleware).

Panic: Recovery middleware Gin captura — pero errores de negocio no son panics. Usa errors values. Tests: assert status + error code por scenario con table-driven httptest.

Mapea errores de dominio tipados a HTTP: `ErrNotFound`→404, `ErrConflict`→409, `ErrUnauthorized`→401. Usa `errors.Is/As` — no compares strings. NestJS `HttpException` subclasses ↔ tipos error Go.

No expongas stack traces ni mensajes SQL al cliente. Log interno con slog incluye trace_id.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest NotFoundException → errors.Is(err, ErrNotFound) → 404. ExceptionFilter global ≈ respondError helper o middleware. HttpException.getStatus() ≈ switch domain error. Never throw for flow control — Go idiom returns error.

---

## Ejemplos

### Ejemplo 1: Domain errors

```go
var (
    ErrNotFound      = errors.New("not found")
    ErrConflict      = errors.New("conflict")
    ErrUnauthorized  = errors.New("unauthorized")
)

func MapError(err error) (int, string) {
    switch {
    case errors.Is(err, ErrNotFound):
        return http.StatusNotFound, "NOT_FOUND"
    case errors.Is(err, ErrConflict):
        return http.StatusConflict, "CONFLICT"
    default:
        return http.StatusInternalServerError, "INTERNAL"
    }
}
```

### Ejemplo 2: Handler mapping

```go
func (h *UserHandler) Get(c *gin.Context) {
    user, err := h.svc.Get(c.Request.Context(), c.Param("id"))
    if err != nil {
        status, code := MapError(err)
        if status >= 500 {
            slog.Error("get user", "err", err)
        }
        c.JSON(status, gin.H{"error": gin.H{"code": code, "message": err.Error()}})
        return
    }
    c.JSON(http.StatusOK, ToUserResponse(user))
}
```

### Ejemplo 3: Wrapped error

```go
func (s *UserService) Get(ctx context.Context, id string) (domain.User, error) {
    u, err := s.repo.FindByID(ctx, id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return domain.User{}, ErrNotFound
        }
        return domain.User{}, fmt.Errorf("repo find %s: %w", id, err)
    }
    return u, nil
}
```


---

## Buenas prácticas

1. Domain errors sin dependencia HTTP
2. MapError centralizado en transport
3. Log 5xx con detalle, responde genérico
4. errors.Is/As para matching
5. Wrap con contexto en cada capa

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| err.Error() SQL al client | Info leak | Map a INTERNAL |
| http.Status en domain | Acoplamiento | Sentinel errors domain |
| Panic en business logic | 500 opaco | Return error |
| Status 200 con error body | Contrato roto | Status code correcto |

---

## Ejercicio guiado

1. Define ErrNotFound, ErrConflict en domain.
2. MapError helper + tests table.
3. UserHandler usa MapError en Get/Create.
4. Test 404 y 409 con httptest.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Middleware Gin que captura c.Errors() y unifica JSON error schema.

---

## Recursos

- https://pkg.go.dev/errors
- https://go.dev/blog/go1.13-errors
- https://gin-gonic.com/docs/examples/custom-middleware/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] errors.Is mapping
- [ ] Sin leak SQL en 500

**Siguiente:** [Día 30 — API versionada](../dia-05/dia-05.md)
