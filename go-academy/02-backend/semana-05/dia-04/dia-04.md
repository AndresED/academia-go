# Día 24 — Request y Response

**Módulo:** 02 Backend | **Semana:** 5 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Parsear query params, headers y body JSON de forma segura
- Escribir respuestas JSON/XML con status y headers correctos
- Limitar tamaño de body y validar Content-Type
- Aplicar patrones equivalentes a DTOs y pipes en NestJS

---

## Teoría

**http.Request** expone `URL.Query()` para query params, `Header.Get()` para headers, `r.Body` como `io.ReadCloser` para payload. Siempre limita lectura: `http.MaxBytesReader(w, r.Body, 1<<20)` evita DoS por body gigante — similar a body-parser limits en Express/NestJS.

Decode JSON: `json.NewDecoder(r.Body).Decode(&dto)` con `DisallowUnknownFields()` en APIs strict. Para form data `r.ParseForm()` o `r.ParseMultipartForm`. Path params via `r.PathValue` o chi `chi.URLParam(r, "id")`. Convierte strings a tipos con validación — no confíes en cast directo.

**Response**: `w.Header().Set("Content-Type", "application/json")` antes de body. `w.WriteHeader(201)` una sola vez. `json.NewEncoder(w).Encode(v)` streaming-friendly. Errores API: struct `{ "error": { "code": "...", "message": "..." } }` consistente — facilita clients y observabilidad.

Headers de seguridad: `X-Content-Type-Options: nosniff`, cache control en endpoints sensibles. CORS headers en middleware. ETag/If-None-Match para caching opcional. No expongas stack traces en producción — mensaje genérico 500.

Content negotiation: Accept header para JSON vs protobuf en APIs híbridas. Compression `gzip` via middleware wrapping ResponseWriter — stdlib `compress/gzip`. NestJS `@Header()` decorators → `w.Header().Set` manual o helper.

Testing: `httptest.NewRequest(http.MethodPost, "/users", strings.NewReader(body))` + `httptest.NewRecorder()`. Assert status, Content-Type, JSON body con `json.Unmarshal` del recorder body.

Limita body con `http.MaxBytesReader` para evitar OOM en POST grandes. Parse JSON con `json.Decoder` y `DisallowUnknownFields()` en APIs estrictas — rechaza campos extra que clientes envían por error.

Respuestas consistentes: envelope `{data, error, meta}` o RFC 7807 Problem Details. NestJS exception filters mapean a JSON; en Go centraliza en helper `writeJSON(w, status, v)`.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest `@Body() dto` + class-validator ≈ manual Decode + validate struct tags o go-playground/validator. `@Query()` ≈ r.URL.Query(). `@Res()` custom ≈ ResponseWriter directo — evítalo en Nest; en Go es normal. Exception filters → map domain error to HTTP status helper.

---

## Ejemplos

### Ejemplo 1: Decode JSON limitado

```go
func createUser(w http.ResponseWriter, r *http.Request) {
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()
    var req CreateUserRequest
    if err := dec.Decode(&req); err != nil {
        writeError(w, http.StatusBadRequest, "invalid_json", err.Error())
        return
    }
    // validate + use case...
}
```

### Ejemplo 2: JSON response

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
    w.Header().Set("Content-Type", "application/json; charset=utf-8")
    w.WriteHeader(status)
    _ = json.NewEncoder(w).Encode(v)
}
```

### Ejemplo 3: Query params

```go
func listUsers(w http.ResponseWriter, r *http.Request) {
    q := r.URL.Query()
    page, _ := strconv.Atoi(q.Get("page"))
    if page < 1 {
        page = 1
    }
    limit, _ := strconv.Atoi(q.Get("limit"))
    if limit <= 0 || limit > 100 {
        limit = 20
    }
    // svc.List(ctx, page, limit)
}
```


---

## Buenas prácticas

1. MaxBytesReader en todo POST/PUT/PATCH
2. Content-Type application/json explícito
3. Errores API con schema consistente
4. Validar y acotar query params numéricos
5. Tests con httptest por content-type y status

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Body sin limit | DoS memoria | MaxBytesReader |
| Decode sin DisallowUnknown | Campos extra silenciosos | Strict decode |
| WriteHeader múltiple | Solo first cuenta | Helper writeJSON |
| Query sin defaults | page=0 bugs | Defaults y max limits |

---

## Ejercicio guiado

1. POST /users decode CreateUserRequest con límite 64KB.
2. GET /users paginado query page/limit validados.
3. Helper writeJSON y writeError compartidos.
4. Tests bad JSON, unknown fields, pagination edge cases.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa middleware que rechace requests sin Content-Type application/json en POST.

---

## Recursos

- https://pkg.go.dev/net/http#Request
- https://pkg.go.dev/encoding/json
- https://go.dev/doc/articles/wiki/#tmp_3

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Body size limit
- [ ] Error response schema

**Siguiente:** [Día 25 — HTTP en producción](../dia-05/dia-05.md)
