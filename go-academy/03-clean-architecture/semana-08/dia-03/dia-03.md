# Día 38 — Ports e interfaces

**Módulo:** 03 Clean Architecture | **Semana:** 8 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir ports (interfaces) en dominio/application consumidos por use cases
- Aplicar dependency inversion: high-level no depende de low-level
- Diseñar interfaces pequeñas idiomáticas en Go
- Comparar ports NestJS con interfaces Go en consumer package

---

## Teoría

**Ports** son interfaces que el dominio/application define para necesidades externas: `UserRepository`, `PaymentGateway`, `EventPublisher`, `Clock`. **Adapters** implementan esos ports en infra — postgres repo, Stripe client, NATS publisher. Dependency Inversion: use case depende de port, adapter depende de use case/domain.

Idioma Go: **interfaces pequeñas** — `io.Reader`, `io.Writer` style. Prefer `OrderReader`, `OrderWriter` o single `OrderRepository` si cohesión alta. Interface en package consumer (use case define lo que necesita) vs provider — Go convention: define interface donde se usa, no donde se implementa.

No interfaces prematuras — solo cuando hay múltiples impl o testing mocks. Un postgres repo concreto sin interface hasta segundo consumer es OK en scripts; en servicios production interface desde día uno para tests.

Compile-time check: `var _ OrderRepository = (*PostgresOrderRepo)(nil)` asegura adapter implementa port. Generics ocasionales `Repository[T]` — no overuse.

Ports secundarios: `TxManager`, `IDGenerator`, `Hasher` — abstraen infra testeable (fake clock, mock hasher). Domain service puro sin ports si solo lógica calculada.

Documenta ports con comentarios godoc — contrato Save upsert o insert, FindByID error not found vs internal. Consistencia error handling across adapters.

Interfaces pequeñas en paquete application: `OrderRepository` con solo métodos necesarios. ISP evita mocks gigantes en tests. El adapter postgres implementa en infrastructure.

No exportes interfaces de infra hacia domain — dependencia apunta hacia adentro.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest abstract UserRepository interface in domain ≈ Go type UserRepository interface in application. @Inject(USER_REPO) token ≈ constructor field interface — Wire/genera wiring semana 9. TypeORM implements repo ≈ postgres adapter struct.

---

## Ejemplos

### Ejemplo 1: Repository port

```go
type UserRepository interface {
    Create(ctx context.Context, u domain.User) error
    FindByEmail(ctx context.Context, email string) (domain.User, error)
    FindByID(ctx context.Context, id domain.UserID) (domain.User, error)
}
```

### Ejemplo 2: Gateway port

```go
type PaymentGateway interface {
    Charge(ctx context.Context, req PaymentRequest) (PaymentResult, error)
}
```

### Ejemplo 3: Compile check

```go
type PostgresUserRepo struct {
    db *sqlx.DB
}

var _ UserRepository = (*PostgresUserRepo)(nil)

func (r *PostgresUserRepo) FindByID(ctx context.Context, id domain.UserID) (domain.User, error) {
    // sqlx query + map to domain
}
```


---

## Buenas prácticas

1. Interfaces en consumer package
2. Interfaces pequeñas y cohesivas
3. var _ Port = (*Adapter)(nil) check
4. Godoc contrato errores
5. Mock/fake para tests unitarios

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Interface gigante 15 métodos | Fat port | Split interfaces |
| Interface en adapter package | Import cycle | Define en application |
| Return sql.Row | Leak infra | Return domain types |
| Interface sin necesidad | YAGNI | Concrete hasta 2nd impl |

---

## Ejercicio guiado

1. Define UserRepository port en application.
2. FakeUserRepo in-memory para tests.
3. Compile check PostgresUserRepo (stub).
4. CreateUser use case usa port only.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Split OrderReader/OrderWriter si casos uso solo leen en query side.

---

## Recursos

- https://go.dev/doc/effective_go#interfaces
- https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- https://github.com/golang/go/wiki/CodeReviewComments#interfaces

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Ports en application
- [ ] Compile-time interface check

**Siguiente:** [Día 39 — Adapters](../dia-04/dia-04.md)
