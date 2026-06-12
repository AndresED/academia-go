# Día 40 — DI manual

**Módulo:** 03 Clean Architecture | **Semana:** 8 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Cablear dependencias en main/composition root sin framework DI
- Aplicar constructor injection explícita en structs
- Organizar wiring legible y testeable
- Comparar DI manual Go con NestJS Module providers

---

## Teoría

**Composition root** (`cmd/api/main.go`) es único lugar que conoce implementaciones concretas: crea DB, repos, use cases, handlers, router. NestJS `AppModule` `@Module({ providers, imports })` centraliza — Go escribe código wiring explícito o genera con Wire semana 9.

**Constructor injection**: `NewCreateUser(repo UserRepository, hasher Hasher) *CreateUser` — dependencias como params, no globals. Evita `var db *sql.DB` package global — imposible test parallel. Service locator anti-pattern.

Orden wiring: config load → infra (DB, clients) → repos → use cases → handlers → HTTP server. Fail fast si env missing. Return cleanup funcs defer close DB.

Testing wiring: `NewApp(deps Deps)` acepta interfaces — test inyecta fakes sin levantar main completo. Integration test puede usar `main_test.go` con testcontainers wiring real.

Packages: `internal/app` optional con `type App struct` encapsulando Run(). Main solo parse flags + app.Run(). Facilita Wire después.

Cuándo Wire/codegen: proyectos >10 use cases — reduce boilerplate `NewX(NewY(...))`. Manual OK labs y servicios pequeños — entender manual primero es pedagógico.

DI manual en `main`: construye repos, use cases, handlers en orden de dependencias. Wire (semana 9) automatiza esto. NestJS module imports/exports ↔ composición explícita en main.

Evita service locator global — pasa dependencias por constructor. Facilita testing sin contenedor IoC mágico.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest AppModule providers array ≈ main() sequential New*. @Injectable() constructor ≈ func NewUseCase(deps). DynamicModule ≈ config-based wiring func. No global ModuleRef — explicit params only.

---

## Ejemplos

### Ejemplo 1: Composition root

```go
func main() {
    cfg := loadConfig()
    db := mustOpenDB(cfg.DatabaseURL)
    defer db.Close()

    userRepo := postgres.NewUserRepo(db)
    hasher := bcrypt.NewHasher()
    createUser := app.NewCreateUser(userRepo, hasher)
    userHandler := http.NewUserHandler(createUser)

    r := gin.New()
    http.RegisterRoutes(r, userHandler)
    r.Run(cfg.Addr)
}
```

### Ejemplo 2: Constructor injection

```go
type CreateUser struct {
    users  UserRepository
    hasher PasswordHasher
}

func NewCreateUser(users UserRepository, hasher PasswordHasher) *CreateUser {
    return &CreateUser{users: users, hasher: hasher}
}
```

### Ejemplo 3: Test wiring

```go
func TestCreateUserIntegration(t *testing.T) {
    db := setupTestDB(t)
    repo := postgres.NewUserRepo(db)
    uc := NewCreateUser(repo, bcrypt.NewHasher())
    _, err := uc.Execute(context.Background(), CreateUserCommand{Email: "a@b.com"})
    require.NoError(t, err)
}
```


---

## Buenas prácticas

1. Wiring solo en main/composition root
2. Constructor injection siempre
3. Sin globals mutables
4. Defer cleanup infra en main
5. App struct opcional encapsula Run

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| init() wiring | Orden opaco | Explicit main |
| Global db var | Tests flaky | Inject via constructors |
| Use case New concreto repo | Skip port | Interface param |
| main 400 líneas | Illegible | Extract app package |

---

## Ejercicio guiado

1. Refactor lab L03 a capas domain/app/infra/http.
2. main.go wiring explícito <80 líneas.
3. Unit test use case fake repo.
4. Integration test wiring real DB.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Extract `internal/app.New(cfg) (*App, error)` con Run y Shutdown.

---

## Recursos

- https://go.dev/doc/effective_go
- https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- https://github.com/google/wire

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Composition root claro
- [ ] Sin globals de infra

**Siguiente:** [Día 41 — Google Wire](../../semana-09/dia-01/dia-01.md)
