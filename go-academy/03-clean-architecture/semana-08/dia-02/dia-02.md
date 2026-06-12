# Día 37 — Use cases

**Módulo:** 03 Clean Architecture | **Semana:** 8 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar application services / use cases orquestando dominio
- Definir inputs/outputs explícitos por caso de uso
- Mantener use cases libres de HTTP y SQL concretos
- Equivaler application layer NestJS con providers/use cases

---

## Teoría

**Use cases** (application services) coordinan flujo: `CreateOrderHandler` recibe command, carga agregados via ports, ejecuta lógica dominio, persiste, retorna result. Un archivo/struct por caso de uso — `create_order.go` con `type CreateOrder struct { repo OrderRepository; ... }` y método `Execute(ctx, cmd) (Result, error)`.

**Commands y queries** (CQRS light): `CreateUserCommand{Email, Password}` input struct; `UserOutput` response — no reutilices DTO HTTP directamente si shape difiere. Nest `@Injectable() CreateUserUseCase` ≈ struct + Execute. Handlers Gin solo traducen HTTP ↔ command.

Use case NO conoce Gin Context ni sql.Rows — depende de **interfaces** definidas en domain o application package. Transacciones: use case abre tx via `UnitOfWork` port o repo.WithTx callback. Orquestación saga simple aquí; event-driven semana avanzada.

Idempotencia: `PlaceOrder` con idempotency key en command — repo check duplicate. Retry-safe use cases críticos en pagos/webhooks. Context propagado para cancel y tracing.

Errores: use case retorna domain errors — no wrap HTTP. Logging en use case con slog contextual (order_id) — o deja logging a middleware/handler según política equipo.

Testing: mock ports (interfaces) — testify/mock o manual fakes. Test happy path + conflict + not found sin levantar HTTP/DB — tests rápidos. Integration tests separados semana 9.

Use case `CreateOrder.Execute(ctx, cmd)` orquesta repos y valida reglas. Un use case por operación de negocio — no un GodService. NestJS `@Injectable` use case ≈ struct + método.

Retorna errores de dominio tipados, no `fmt.Errorf` genérico. Transacciones: `tx.Begin` en use case o unit of work en adapter.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest CreateUserUseCase.execute(dto) ≈ CreateUser.Execute(ctx, cmd). Application service inyecta UserRepository interface ≈ struct field repo UserRepository. @Transactional() ≈ UnitOfWork manual. Controller solo llama use case.

---

## Ejemplos

### Ejemplo 1: Use case struct

```go
type CreateOrder struct {
    orders OrderRepository
    clock  Clock
}

type CreateOrderCommand struct {
    CustomerID string
    Items      []ItemInput
}

func (uc *CreateOrder) Execute(ctx context.Context, cmd CreateOrderCommand) (domain.Order, error) {
    order := domain.NewOrder(cmd.CustomerID, uc.clock.Now())
    for _, it := range cmd.Items {
        if err := order.AddItem(it.SKU, it.Qty, it.Unit); err != nil {
            return domain.Order{}, err
        }
    }
    if err := uc.orders.Save(ctx, order); err != nil {
        return domain.Order{}, fmt.Errorf("save order: %w", err)
    }
    return order, nil
}
```

### Ejemplo 2: Port interface

```go
type OrderRepository interface {
    Save(ctx context.Context, o domain.Order) error
    FindByID(ctx context.Context, id domain.OrderID) (domain.Order, error)
}
```

### Ejemplo 3: Handler delega

```go
func (h *OrderHandler) Create(c *gin.Context) {
    var req CreateOrderRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        handleBindError(c, err)
        return
    }
    order, err := h.createOrder.Execute(c.Request.Context(), req.ToCommand())
    if err != nil {
        respondError(c, err)
        return
    }
    c.JSON(http.StatusCreated, ToOrderResponse(order))
}
```


---

## Buenas prácticas

1. Un use case por operación significativa
2. Commands explícitos entrada
3. Dependencias solo interfaces
4. Execute(ctx, cmd) signature consistente
5. Unit tests con fake repos

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Use case import gin | Capa violada | Solo domain ports |
| God service 20 métodos | SRP roto | Split use cases |
| SQL en use case | No testable | Repo interface |
| Return DTO HTTP | Acoplamiento | Domain o app output |

---

## Ejercicio guiado

1. CreateOrder use case + OrderRepository interface.
2. Fake repo unit test happy + empty items error.
3. OrderHandler delega sin lógica negocio.
4. Clock interface para test timestamps.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa CancelOrder use case con regla solo pending cancellable.

---

## Recursos

- https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-circuit-screaming-similarities/
- https://go.dev/doc/effective_go

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Use case por operación
- [ ] Ports como interfaces

**Siguiente:** [Día 38 — Ports e interfaces](../dia-03/dia-03.md)
