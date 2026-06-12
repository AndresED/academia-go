# Día 41 — Google Wire

**Módulo:** 03 Clean Architecture | **Semana:** 9 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Configurar google/wire para code generation de dependency injection
- Definir provider sets y wire.Build en composition root
- Integrar Wire con Clean Architecture existente
- Comparar Wire con NestJS DI container automático

---

## Teoría

**Google Wire** genera código Go de wiring en compile-time — sin reflection runtime como NestJS container. Anotas `wire.go` con build tag `//go:build wireinject` y `wire.Build(NewSet(...))` — ejecutas `go generate` produciendo `wire_gen.go` commiteado.

**Providers** son funciones constructor: `NewUserRepo(db *sql.DB) UserRepository`, `NewCreateUser(repo UserRepository) *CreateUser`. Wire resuelve grafo dependencias automáticamente — detecta cycles en compile. **Provider sets**: `var AppSet = wire.NewSet(NewDB, NewUserRepo, NewCreateUser, NewHandler)`.

Bindings: `wire.Bind(new(UserRepository), new(*PostgresUserRepo))` mapea interface a impl concreta — equivalente `@Inject(USER_REPO) class PostgresUserRepo`. Config providers: `ProvideConfig` lee env retorna struct.

Workflow: desarrolla providers manuales primero (semana 8) → extrae a wire.go → generate → main llama `InitializeApp(cfg)` generado. CI debe verificar `wire_gen.go` actualizado (`go generate ./...` + git diff).

Limitaciones: Wire no magic lifecycle scopes (request scope Nest) — singletons default. Cleanup: provider retorna `( *App, func(), error)` pattern para defer shutdown. Wire excelente servicios medianos; manual OK microservices tiny.

Alternativas: **fx** (uber) runtime DI con lifecycle hooks — más Nest-like. **dig** container. Wire preferido por zero runtime overhead y errores compile-time.

Wire genera `wire_gen.go` con grafo de dependencias en compile-time — errores de wiring son errores de compilación, no runtime. Providers por constructor; bind interfaces con `wire.Bind`.

Ejecuta `go generate` en CI para verificar wire_gen.go actualizado. NestJS DI es runtime; Wire es estático y explícito.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest Module imports/providers ≈ wire.NewSet. @Injectable() auto-register ≈ provider func. useFactory ≈ provider custom. Request-scoped provider no existe Wire — manual context. go generate ≈ nest build metadata — pero explícito.

---

## Ejemplos

### Ejemplo 1: wire.go inject

```go
//go:build wireinject

package main

import "github.com/google/wire"

func InitializeApp(cfg Config) (*App, error) {
    wire.Build(
        AppSet,
        wire.FieldsOf(new(Config), "DatabaseURL"),
    )
    return nil, nil
}
```

### Ejemplo 2: Provider set

```go
var AppSet = wire.NewSet(
    NewDB,
    postgres.NewUserRepo,
    wire.Bind(new(app.UserRepository), new(*postgres.UserRepo)),
    app.NewCreateUser,
    http.NewUserHandler,
    NewApp,
)
```

### Ejemplo 3: Generated main usage

```go
func main() {
    cfg := loadConfig()
    app, err := InitializeApp(cfg)
    if err != nil {
        log.Fatal(err)
    }
    defer app.Close()
    app.Run()
}
```


---

## Buenas prácticas

1. Commit wire_gen.go generado
2. CI verifica go generate sync
3. Providers retornan interfaces donde aplique
4. wire.Bind para interface→concrete
5. Mantén wire.go solo inject tag

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Olvidar go generate | Build fail CI | Makefile generate target |
| Cycle dependencias | Wire error | Refactor interfaces |
| wire_gen edit manual | Sobrescrito | Solo editar wire.go |
| Provider side effects | Init oculto | Constructors puros |

---

## Ejercicio guiado

1. Añade wire a proyecto semana 8.
2. AppSet con DB, repo, use case, handler.
3. go generate + InitializeApp en main.
4. CI step go generate && git diff --exit-code.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Provider cleanup func que cierra DB en App.Close generado.

---

## Recursos

- https://github.com/google/wire
- https://github.com/google/wire/blob/main/docs/guide.md
- https://go.dev/blog/wire

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] wire_gen.go generado
- [ ] Provider sets definidos

**Siguiente:** [Día 42 — Unit testing avanzado](../dia-02/dia-02.md)
