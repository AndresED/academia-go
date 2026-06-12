# Día 39 — Adapters

**Módulo:** 03 Clean Architecture | **Semana:** 8 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar adapters de infraestructura para ports definidos
- Mapear entre modelos persistencia/HTTP y dominio
- Aislar drivers third-party en capa outer
- Equivaler infrastructure layer NestJS con adapters Go

---

## Teoría

**Adapters** concretizan ports: `PostgresUserRepo`, `StripePaymentAdapter`, `GinUserHandler`, `SMTPEmailSender`. Viven en `internal/infra/postgres`, `internal/adapter/http` — paquetes outer importan inner (domain), nunca al revés. NestJS TypeORM repository implements port — misma idea.

**Mapper** adapter DB ↔ domain: row struct con db tags interno al adapter, func `toDomain(row userRow) domain.User`. No expongas row struct fuera adapter. HTTP adapter maps domain → response DTO. Duplicación controlada vs coupling.

Error translation: `sql.ErrNoRows` → `domain.ErrNotFound` en adapter — use case solo ve domain errors. Wrap errors infra: `fmt.Errorf("postgres find user: %w", err)` para logs, map sentinels outward.

Third-party isolation: import `github.com/stripe/stripe-go` solo en adapter — si cambias provider, tocas solo adapter. Gin import solo en HTTP adapter, no domain.

Config adapter: struct `PostgresConfig{DSN, MaxConns}` injected at construct. Health check adapter Ping para readiness.

Testing adapter: integration test real DB; unit test mapper functions puro. Handler adapter test httptest mocking use case interface.

Adapter postgres traduce `domain.Order` ↔ row SQL; maneja `sql.ErrNoRows` como `ErrNotFound` dominio. HTTP adapter (Gin handler) traduce JSON ↔ command struct.

Mantén adapters sustituibles: integration tests contra adapter real, unit tests con fake in-memory.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde HTTP o gRPC. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet. Aplica principle of least privilege en credenciales de base de datos y colas — el servicio solo necesita permisos mínimos para su bounded context.

---

## Comparación con TypeScript

Nest TypeORM UserRepository implements IUserRepository ≈ PostgresUserRepo. Entity ORM ≠ domain — mapper manual ambos. HttpException filter in controller ≈ respondError in handler adapter. Stripe SDK isolated in infra module.

---

## Ejemplos

### Ejemplo 1: Postgres adapter

```go
type PostgresUserRepo struct {
    db *sqlx.DB
}

func (r *PostgresUserRepo) Create(ctx context.Context, u domain.User) error {
    row := fromDomain(u)
    _, err := r.db.NamedExecContext(ctx,
        `INSERT INTO users (id, email) VALUES (:id, :email)`, row)
    if isUniqueViolation(err) {
        return domain.ErrConflict
    }
    return err
}
```

### Ejemplo 2: HTTP handler adapter

```go
type UserHandler struct {
    createUser *CreateUser
}

func (h *UserHandler) Create(c *gin.Context) {
    var req dto.CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        writeBindError(c, err)
        return
    }
    user, err := h.createUser.Execute(c.Request.Context(), req.ToCommand())
    if err != nil {
        writeAppError(c, err)
        return
    }
    c.JSON(http.StatusCreated, dto.FromDomain(user))
}
```

### Ejemplo 3: Mapper

```go
type userRow struct {
    ID    string `db:"id"`
    Email string `db:"email"`
}

func toDomain(r userRow) domain.User {
    return domain.NewUser(domain.UserID(r.ID), r.Email)
}
```


---

## Buenas prácticas

1. Adapters en internal/infra o adapter
2. Mappers explícitos DB/domain/HTTP
3. Traducir errores infra a domain
4. Third-party solo en adapters
5. Integration tests adapters críticos

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Domain import sqlx | Hexagon roto | Mapper en adapter |
| ORM model en handler | Leak | DTO response |
| Adapter sin error map | sql leak use case | ErrNotFound mapping |
| Handler con SQL | Capas mezcladas | Solo use case call |

---

## Ejercicio guiado

1. PostgresUserRepo implements UserRepository.
2. toDomain/fromDomain mappers + mapper tests.
3. UserHandler HTTP adapter delega CreateUser.
4. Integration test Create+Find real Postgres.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Adapter cache Redis implementando UserReader port con TTL.

---

## Recursos

- https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-circuit-screaming-similarities/
- https://jmoiron.github.io/sqlx/
- https://gin-gonic.com/docs/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Mappers domain↔infra
- [ ] Errores traducidos en adapter

**Siguiente:** [Día 40 — DI manual](../dia-05/dia-05.md)
