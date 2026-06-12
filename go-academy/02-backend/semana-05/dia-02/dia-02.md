# Día 22 — Handlers y routing

**Módulo:** 02 Backend | **Semana:** 5 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Diseñar handlers RESTful con métodos HTTP y paths versionados
- Organizar routing con ServeMux Go 1.22+ o chi router
- Separar registro de rutas de lógica de negocio
- Mapear patrones NestJS Controller/Module a composición Go

---

## Teoría

**Handlers** en Go son funciones finales del pipeline HTTP: parsean input, llaman servicios, escriben JSON. Mantén handlers delgados — misma regla que controllers NestJS. Un handler típico: validar método, extraer path params, decode body, invocar use case, mapear error a status, encode response.

**ServeMux Go 1.22+** soporta `GET /items/{id}` y métodos explícitos — antes se usaba gorilla/mux o chi. `{id}` captura segmentos; `r.PathValue("id")` lee params. Agrupa rutas por recurso: `/users`, `/users/{id}` con handlers distintos. Prefijo `/api/v1` en un sub-mux montado con `http.StripPrefix` o rutas absolutas.

**chi** (go-chi/chi) es router ligero compatible net/http: `r.Get("/users/{id}", h.GetUser)`, middleware chain, sub-routers. No impone framework — solo routing + composición. Equivalente mental a `@Controller('users')` + `@Get(':id')` pero sin reflection ni DI automático.

Organización de código: paquete `internal/http` o `internal/transport/http` con struct `Server` que recibe dependencias (repos, loggers). Método `Routes()` retorna `http.Handler`. `main` solo wiring y ListenAndServe. Facilita tests con `httptest.NewServer`.

Method not allowed y 404: ServeMux retorna 404 automático; valida `r.Method` manualmente o deja que mux enrute por método. OPTIONS/CORS en middleware. HEAD debe comportarse como GET sin body — algunos routers lo manejan automáticamente.

Versionado de API: path `/v1/` vs header `Accept-Version` — path es más visible en logs y gateways. Registra v1 y v2 en muxes separados para deprecación gradual sin romper clientes legacy.

Go 1.22+ enruta con `mux.HandleFunc("GET /users/{id}", h)` — método y path en patrón. Agrupa rutas por versión `/v1/` y recurso. En NestJS `@Controller('users')` + `@Get(':id')` es equivalente declarativo; en stdlib el orden de registro importa para patrones conflictivos.

Extrae handlers a structs con dependencias inyectadas manualmente — preparación para semana 8. Un handler = una responsabilidad HTTP; lógica de negocio vive en use case.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest `@Get(':id')` → `mux.HandleFunc("GET /users/{id}", ...)`. Module imports → constructor `NewServer(deps)`. Guards → middleware antes del handler final. Pipes validation → manual o librería en handler. Swagger auto → swaggo/swag o OpenAPI hand-written.

---

## Ejemplos

### Ejemplo 1: ServeMux 1.22

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    user, err := svc.GetUser(r.Context(), id)
    if err != nil {
        http.Error(w, err.Error(), http.StatusNotFound)
        return
    }
    json.NewEncoder(w).Encode(user)
})
```

### Ejemplo 2: chi router

```go
r := chi.NewRouter()
r.Route("/api/v1", func(r chi.Router) {
    r.Get("/users/{id}", h.GetUser)
    r.Post("/users", h.CreateUser)
})
http.ListenAndServe(":8080", r)
```

### Ejemplo 3: Server struct

```go
type Server struct {
    users UserService
    log   *slog.Logger
}

func (s *Server) Routes() http.Handler {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /health", s.health)
    mux.HandleFunc("GET /users/{id}", s.getUser)
    return mux
}
```


---

## Buenas prácticas

1. Handlers delgados — lógica en services/use cases
2. Un mux o router por servicio
3. Path versionado /api/v1 desde inicio
4. PathValue/chi URL params tipados en capa handler
5. httptest para cada ruta crítica

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Lógica DB en handler | No testable | Extrae service layer |
| Rutas sin método | GET/POST confusión | Registra método explícito |
| StripPrefix mal | 404 misterioso | Test con httptest |
| Params sin validar | SQL injection vía id | Valida UUID/int |

---

## Ejercicio guiado

1. API REST users: GET/POST /api/v1/users, GET /users/{id}.
2. Struct Server con UserService inyectado.
3. JSON encode/decode en handlers.
4. Tests table-driven por ruta con httptest.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade sub-router admin con middleware auth stub separado de rutas públicas.

---

## Recursos

- https://go.dev/blog/routing-enhancements
- https://github.com/go-chi/chi
- https://pkg.go.dev/net/http#ServeMux

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Routing versionado
- [ ] Handlers delgados

**Siguiente:** [Día 23 — Middleware](../dia-03/dia-03.md)
