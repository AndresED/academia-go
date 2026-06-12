# Día 35 — Lab API REST Usuarios + JWT

**Módulo:** 02 Backend | **Semana:** 7 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Construir API REST completa de usuarios con Gin y PostgreSQL
- Integrar registro, login JWT y rutas protegidas
- Aplicar migraciones, repositorio sqlx y validación DTO
- Entregar lab L03 portfolio-ready para SaaS auth service

---

## Teoría

Este laboratorio **L03** consolida semanas 5-7: Gin HTTP, PostgreSQL persistencia, JWT auth, validación y errores estructurados. Escenario: **SaaS auth service** — microservicio identidad para producto B2B que necesita registro, login y perfil usuario autenticado.

Arquitectura objetivo: `cmd/api/main.go` wiring; `internal/handler` auth + user; `internal/service` reglas negocio; `internal/repo/postgres` sqlx; `internal/domain` User entity; `migrations/` goose. Separación permite test service con mock repo y test HTTP con DB real.

Endpoints mínimos: `POST /api/v1/auth/register`, `POST /api/v1/auth/login` → `{ access_token }`, `GET /api/v1/users/me` (auth), `GET /api/v1/users/:id` (auth admin o self). Password nunca en responses — UserResponse DTO. Email unique → 409 Conflict.

Quality bar: migraciones up/down, tests integración auth flow, golangci-lint, README con curl examples y env vars. Docker Compose Postgres para dev. Health + readiness con DB ping.

Seguridad checklist: bcrypt cost default, JWT secret env, rate limit login básico opcional, validación email/password, no loguear tokens. CORS configurado si frontend consume.

Extensión portfolio: refresh tokens, roles admin/user, OpenAPI spec — documenta roadmap en README si no implementado.

Lab usuarios: hash bcrypt/argon2 con cost adecuado; nunca loguees passwords. Middleware auth extrae sub del JWT, carga user en context, handlers autorizan por rol.

Tests integration con DB testcontainer o docker-compose en CI. Limpia datos entre tests con transacciones rollback o truncate.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Equivalente NestJS módulo Auth (JwtModule, UsersModule, Passport) + Prisma User — aquí wiring manual. Lab demuestra que Go alcanza mismo scope sin framework DI — prepara Clean Arch semana 8.

---

## Ejemplos

### Ejemplo 1: Register handler sketch

```go
func (h *AuthHandler) Register(c *gin.Context) {
    var req RegisterRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        handleBindError(c, err)
        return
    }
    token, err := h.auth.Register(c.Request.Context(), req)
    if errors.Is(err, service.ErrEmailTaken) {
        c.JSON(http.StatusConflict, gin.H{"error": gin.H{"code": "EMAIL_TAKEN"}})
        return
    }
    c.JSON(http.StatusCreated, gin.H{"access_token": token})
}
```

### Ejemplo 2: Protected route

```go
me := v1.Group("/users", AuthMiddleware(cfg.JWTSecret))
me.GET("/me", userHandler.Me)
```

### Ejemplo 3: User migration

```go
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'user',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```


---

## Buenas prácticas

1. Capas handler/service/repo
2. Migraciones versionadas
3. JWT + bcrypt sin shortcuts
4. Tests integración auth flow
5. README con Docker Compose

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Password en JSON response | Critical leak | UserResponse DTO |
| Migrar en handler | Race multi-pod | Init job o main once |
| Skip tests auth | Regressions | httptest full flow |
| JWT secret dev en repo | Security incident | Env only |

---

## Ejercicio guiado

Sigue spec del lab — implementa por fases: migrations, repo, service, auth, handlers, tests, README.

---

## Laboratorio

### L03 — API REST Usuarios + JWT

**Contexto:** SaaS B2B necesita microservicio de identidad con registro, login JWT y perfil autenticado.

**Requisitos:**
- Postgres + migraciones goose/golang-migrate
- `POST /api/v1/auth/register` { email, password }
- `POST /api/v1/auth/login` → { access_token, token_type: "Bearer" }
- `GET /api/v1/users/me` requiere Bearer token
- Validación email/password; errores JSON estructurados

**Criterios de aceptación:**
- [ ] `docker compose up` levanta API + Postgres
- [ ] Register → Login → /me flow funciona via curl
- [ ] Email duplicado retorna 409
- [ ] Token inválido retorna 401
- [ ] `go test ./... -race` incluye tests integración auth
- [ ] README: env vars, endpoints, ejemplos curl
- [ ] Password hash bcrypt; nunca en logs/responses


---

## Reto adicional

Añade rol admin y GET /users/:id restringido a admin o self.

---

## Recursos

- https://gin-gonic.com/docs/
- https://github.com/golang-jwt/jwt
- https://github.com/pressly/goose

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab L03 en GitHub
- [ ] Auth flow test integración

**Siguiente:** [Día 36 — Entities y dominio](../../semana-08/dia-01/dia-01.md)
