# Día 26 — Introducción a Gin

**Módulo:** 02 Backend | **Semana:** 6 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Inicializar proyecto Gin y entender su router basado en httprouter
- Registrar rutas GET/POST/PUT/DELETE con grupos y parámetros
- Ejecutar servidor Gin con modo debug/release
- Comparar Gin con NestJS Express adapter y sus convenciones

---

## Teoría

**Gin** (gin-gonic/gin) es el framework HTTP más usado en Go: router radix-tree rápido, middleware chain, binding JSON, render helpers. Se monta sobre net/http — `gin.Engine` implementa `http.Handler`, compatible con middleware stdlib y despliegue estándar.

Bootstrap: `r := gin.Default()` incluye Logger + Recovery middleware. Producción: `gin.New()` + middleware custom sin Logger verbose. `gin.SetMode(gin.ReleaseMode)` silencia debug routes. `r.Run(":8080")` es atajo de ListenAndServe — prefer `http.Server` + `r` como Handler en prod para timeouts.

**Routing**: `r.GET("/users/:id", handler)` — params `:id` via `c.Param("id")`. **Groups**: `v1 := r.Group("/api/v1")` aplica prefix y middleware compartido. Equivalente Nest `@Controller('api/v1/users')`. Nested groups para admin vs public.

**gin.Context** es el hub por request: wrap Request/ResponseWriter, params, query, binding, JSON render. Pasa `c.Request.Context()` a servicios — no almacenes Context en structs long-lived. `c.Abort()` detiene chain middleware; `c.Next()` continúa.

Performance: Gin evita alloc excesiva vs mux naive en benchmarks sintéticos — en APIs reales DB domina. El valor real es ergonomía: binding, validation hooks, grouped routes, test helpers `httptest` con `r.ServeHTTP`.

Cuándo NO Gin: gRPC-only services, ultra-minimal sidecars, o equipos que prefieren chi/stdlib sin magic. Gin añade dependencia y API propia — trade-off productividad vs simplicidad stdlib semana 5.

Gin usa `gin.Engine` con mode release en prod (`gin.SetMode(gin.ReleaseMode)`). Benchmarks muestran menor alloc que stdlib en routing denso — trade-off: API propia vs stdlib. NestJS sobre Express es más lento que Gin puro; la productividad del framework compensa en equipos TS.

Estructura proyecto Gin: `cmd/api`, `internal/handler`, `internal/middleware`, `internal/config`. No mezcles routes en main — usa `routes.Register(e, deps)`.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest `@Module` + `@Controller` ≈ gin.Engine + Group. `@Param('id')` ≈ c.Param. `@Injectable()` services → structs inyectados en handler closures o struct Server. Nest built-in ValidationPipe ≈ c.ShouldBindJSON + validator tags (día 6.3).

---

## Ejemplos

### Ejemplo 1: Bootstrap Gin

```go
func main() {
    gin.SetMode(gin.ReleaseMode)
    r := gin.New()
    r.Use(gin.Recovery())
    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })
    r.Run(":8080")
}
```

### Ejemplo 2: Route groups

```go
v1 := r.Group("/api/v1")
{
    users := v1.Group("/users")
    users.GET("/:id", getUser)
    users.POST("", createUser)
}
admin := v1.Group("/admin", authMiddleware())
admin.GET("/stats", stats)
```

### Ejemplo 3: Handler con Context

```go
func getUser(c *gin.Context) {
    id := c.Param("id")
    user, err := userSvc.Find(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": "not found"})
        return
    }
    c.JSON(http.StatusOK, user)
}
```


---

## Buenas prácticas

1. ReleaseMode en producción
2. Groups para versionado y middleware scope
3. Context de request a servicios via c.Request.Context()
4. Recovery middleware siempre
5. http.Server wrapper para timeouts en prod

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Default logger en prod | Logs ruidosos | gin.New() + slog |
| Guardar *gin.Context | Race/leak | Solo en handler scope |
| Run sin graceful shutdown | Deploy brusco | http.Server.Shutdown |
| Params sin validar | IDs inválidos | Bind/validate UUID |

---

## Ejercicio guiado

1. Proyecto Gin `go-academy-w6` con /health y /api/v1/ping.
2. Group v1 con middleware request ID.
3. GET /users/:id stub JSON.
4. Test con httptest.NewRecorder + r.ServeHTTP.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Monta Gin como http.Handler en Server con graceful shutdown semana 5.

---

## Recursos

- https://gin-gonic.com/docs/
- https://github.com/gin-gonic/gin
- https://pkg.go.dev/github.com/gin-gonic/gin

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Gin groups y params
- [ ] ReleaseMode configurado

**Siguiente:** [Día 27 — Controllers y DTOs](../dia-02/dia-02.md)
