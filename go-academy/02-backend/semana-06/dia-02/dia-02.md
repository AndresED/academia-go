# Día 27 — Controllers y DTOs

**Módulo:** 02 Backend | **Semana:** 6 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Estructurar handlers Gin en controllers con dependencias inyectadas
- Separar request/response DTOs del dominio
- Organizar paquetes internal/handler, internal/dto, internal/service
- Replicar capa presentación NestJS sin acoplar entidades de dominio

---

## Teoría

**Controllers** en Gin son structs con métodos handler: `type UserHandler struct { svc UserService }` + `func (h *UserHandler) Get(c *gin.Context)`. Registro: `users.GET("/:id", h.Get)`. Constructor `NewUserHandler(svc)` centraliza wiring — equivalente Nest controller con constructor injection.

**DTOs** (Data Transfer Objects): structs con tags JSON y validación en paquete `dto` o `transport`. `CreateUserRequest` con `json:"email" binding:"required,email"`. Response `UserResponse` omite password hash — mapeo explícito desde entidad dominio. Nunca serialices entidad DB directamente.

Mappers: funciones `ToUserResponse(u domain.User) dto.UserResponse` — sin reflection mágica. En NestJS AutoMapper o manual mapping en service; Go favorece funciones puras testeables. Mantén DTOs cerca de HTTP layer, no en domain.

Binding automático: `c.ShouldBindJSON(&req)`, `c.ShouldBindQuery(&q)`, `c.ShouldBindUri(&uri)`. Errores binding → 400 con detalle campo. `binding` tags usan go-playground/validator — subset de class-validator decorators.

Organización: `cmd/api/main.go` wiring; `internal/handler/user.go`; `internal/service/user.go`; `internal/domain/user.go`. Un archivo handler por agregado. Evita `main.go` con 500 líneas de handlers.

OpenAPI: swaggo/swag genera spec desde anotaciones en handlers — similar @ApiProperty Nest. O mantén OpenAPI YAML hand-written como source of truth — codegen Go types opcional.

DTOs de request/response separados de entidades de dominio — nunca expongas struct DB directamente. Binding Gin `c.ShouldBindJSON(&req)` + validación en capa application. NestJS DTO + class-validator ↔ struct tags + validator/v10 en Go.

Controllers delgados: bind, llamar use case, mapear error a HTTP. Máximo 15-20 líneas por handler en CRUD típico.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest `@Body() CreateUserDto` ≈ ShouldBindJSON + struct tags. Entity User ≠ UserResponse — mismo principio. `@Controller('users')` class UserController ≈ UserHandler struct. Module providers → main wiring manual o Wire semana 9.

---

## Ejemplos

### Ejemplo 1: Controller struct

```go
type UserHandler struct {
    svc service.UserService
}

func NewUserHandler(svc service.UserService) *UserHandler {
    return &UserHandler{svc: svc}
}

func (h *UserHandler) Register(r gin.IRoutes) {
    r.POST("/users", h.Create)
    r.GET("/users/:id", h.Get)
}
```

### Ejemplo 2: Request DTO

```go
type CreateUserRequest struct {
    Email    string `json:"email" binding:"required,email"`
    Password string `json:"password" binding:"required,min=8"`
}

func (h *UserHandler) Create(c *gin.Context) {
    var req CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    // h.svc.Create(...)
}
```

### Ejemplo 3: Response mapper

```go
type UserResponse struct {
    ID    string `json:"id"`
    Email string `json:"email"`
}

func ToUserResponse(u domain.User) UserResponse {
    return UserResponse{ID: u.ID, Email: u.Email}
}
```


---

## Buenas prácticas

1. Handler struct con dependencias explícitas
2. DTOs separados de domain entities
3. Mappers puros y testeables
4. Un handler file por agregado
5. No exponer campos internos en JSON

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Entidad domain en JSON | Leak password hash | Response DTO + mapper |
| Handlers en main | No escalable | Paquete internal/handler |
| Bind sin validar | Datos basura en DB | binding tags |
| Mapper en handler inline | Duplicación | Función ToXResponse |

---

## Ejercicio guiado

1. UserHandler con Create/Get y UserService mock.
2. CreateUserRequest + UserResponse con mappers.
3. Register routes en main.
4. Tests handler con mock service httptest.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Genera OpenAPI spec mínima YAML alineada con tus DTOs actuales.

---

## Recursos

- https://gin-gonic.com/docs/examples/binding-and-validation/
- https://github.com/swaggo/swag
- https://go.dev/doc/effective_go

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] DTOs vs domain
- [ ] Controller struct pattern

**Siguiente:** [Día 28 — Validación](../dia-03/dia-03.md)
