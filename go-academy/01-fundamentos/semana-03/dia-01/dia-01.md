# Día 11 — Errores idiomáticos

**Módulo:** 01 Fundamentos | **Semana:** 3 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Aplicar el patrón `(T, error)` en toda la codebase
- Crear y envolver errores con `errors.New`, `fmt.Errorf` y `%w`
- Usar `errors.Is` y `errors.As` para inspección en capas superiores
- Mapear errores de dominio a respuestas HTTP sin filtrar internals

---

## Teoría

Go trata los errores como **valores**, no excepciones. Toda función que puede fallar retorna `error` como último valor. El flujo idiomático es `if err != nil { return ..., err }` — verbose pero explícito y trazable en logs. Para un NestJS developer acostumbrado a `try/catch` y `HttpException`, el equivalente es propagar error hasta el controller/handler y traducir una sola vez a status code.

`errors.New("msg")` crea error estático; `fmt.Errorf("context: %w", err)` **envuelve** preservando cadena causal. `%w` es clave: habilita `errors.Is` y `errors.As` en capas superiores. Sin `%w` (solo `%v`) pierdes la identidad del error original — anti-patrón en repos y use cases.

Define **errores sentinela** en dominio: `var ErrNotFound = errors.New("not found")`. Compara con `errors.Is(err, ErrNotFound)` en handlers para retornar 404. Para errores con datos (validation), usa **custom types** `type ValidationError struct { Field, Msg string }` implementando `Error() string`. `errors.As` extrae el tipo concreto.

No uses `panic` para flujo de negocio — reservado para programación incorrecta irrecuperable o init fatal. En HTTP handlers, `recover` middleware captura panics no esperados y retorna 500. En NestJS `throw new NotFoundException()` es común; en Go retorna `ErrNotFound` y el handler decide.

Logging de errores: logea **una vez** en la frontera (handler, worker main) o en el punto donde enriqueces contexto — no en cada capa. Usa `fmt.Errorf("repo FindByID id=%d: %w", id, err)` al envolver. Evita loguear y retornar el mismo error sin valor añadido (double logging). Structured logging con `slog` acepta `err` attribute.

Multi-error y aggregates: Go 1.20+ `errors.Join(errs...)` combina varios errores — útil en validación de múltiples campos o shutdown de servicios. Para APIs públicas, nunca expongas mensajes internos de DB — mapea a códigos estables (`USER_NOT_FOUND`) en body JSON.

En servicios NestJS centralizas excepciones con filters; en Go el patrón equivalente es un **error mapper** en capa HTTP que traduce `errors.Is`/`errors.As` a status y body RFC 7807 Problem Details. Mantén errores de infraestructura (timeout, connection refused) separados de errores de negocio para alertas y retries correctos en workers.

---

## Comparación con TypeScript

`throw`/`catch` → `(T, error)` + early return. `instanceof NotFoundException` → `errors.Is`. Custom exception classes → sentinel + typed errors. `cause` en Error → `%w`. Nest Exception filters → single HTTP error mapper middleware.

---

## Ejemplos

### Ejemplo 1: Wrap con %w

```go
func loadUser(id int64) (*User, error) {
    u, err := repo.Find(id)
    if err != nil {
        return nil, fmt.Errorf("loadUser id=%d: %w", id, err)
    }
    return u, nil
}
```

### Ejemplo 2: errors.Is y As

```go
if errors.Is(err, ErrNotFound) {
    http.Error(w, "not found", 404)
}
var ve ValidationError
if errors.As(err, &ve) {
    // 422 con detalle campo
}
```

### Ejemplo 3: Sentinel dominio

```go
var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
)
```


---

## Buenas prácticas

1. Retorna error como último valor — siempre
2. Envuelve con contexto `%w` en cada capa que añade info
3. Define errores de dominio en package domain, no strings mágicos
4. Mapea a HTTP en un solo lugar (middleware o helper)
5. No compares strings de err.Error() — usa Is/As

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Comparar err.Error() == "..." | Frágil ante wrap | Usa errors.Is |
| Ignorar error con `_` | Fallos silenciosos | Maneja o documenta ignore |
| panic en validación input | 500 en vez de 400 | Retorna ValidationError |
| %v en vez de %w | Pierdes unwrap | Usa %w al propagar |

---

## Ejercicio guiado

1. Paquete `catalog` con ErrNotFound, ErrInvalidSKU.
2. Repo memoria + service GetProduct envolviendo errores.
3. Handler fake mapea Is/As a status codes.
4. Test: not found, invalid, wrap chain con Is.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa `DomainError` con Code string + Unwrap; mapper HTTP genérico por Code.

---

## Recursos

- https://go.dev/blog/error-handling-and-go
- https://pkg.go.dev/errors
- https://go.dev/doc/effective_go#errors

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Uso %w correctamente
- [ ] Mapeo errores dominio a HTTP

**Siguiente:** [Día 12 — Paquetes/visibilidad](../dia-02/dia-02.md)
