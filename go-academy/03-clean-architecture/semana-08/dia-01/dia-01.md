# Día 36 — Entities y dominio

**Módulo:** 03 Clean Architecture | **Semana:** 8 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Modelar entidades y value objects sin dependencias de infraestructura
- Encapsular invariantes de negocio en el dominio
- Distinguir entidades, value objects y agregados DDD práctico
- Comparar domain layer Go con domain NestJS/TypeScript

---

## Teoría

**Entities** representan objetos con identidad persistente: `User`, `Order`, `Product`. Tienen ID único y ciclo de vida. En Go son structs en paquete `domain` o `internal/domain` sin imports de sql, gin, jwt — solo stdlib quizás `time`, `errors`. NestJS domain entity class sin `@Entity()` decorator de TypeORM en capa pura.

**Value objects** no tienen identidad — definidos por atributos: `Money`, `Email`, `Address`. Inmutables preferiblemente: métodos retornan nuevo valor. Constructor `NewMoney(amount, currency)` valida currency ISO. Comparación por valor, no puntero. Evita primitive obsession (`string` email suelto).

**Agregados** agrupan entities + VOs con root entity (`Order` root con `LineItems`). Mutaciones externas solo via root — mantiene consistencia. Repository persiste agregado entero. En Go no hay aggregate framework — disciplina manual en service/use case.

Invariantes en dominio: `order.AddItem()` rechaza quantity <= 0; `user.Activate()` idempotente. Retorna error de dominio tipado, no HTTP status. Rich domain vs anemic (getters/setters sin lógica) — prefer rich en reglas complejas.

Sin tags JSON/DB en entities puras opcional — algunos equipos tags solo en infra DTOs. Domain events (`OrderPlaced`) como structs para pub/sub futuro — interface `Event` con `OccurredAt()`.

Testing domain: puro unit test sin mocks — table-driven invariantes. Más rápido y estable que tests HTTP. Base de pirámide testing semana 9.

Entidades sin tags JSON/DB — pure domain. Mappers explícitos en adapters traducen a persistencia/DTO. Invariantes en constructores `NewOrder(...)` — rechaza estados inválidos al crear.

Value objects (`Money`, `Email`) encapsulan validación. DDD táctico sin sobre-ingeniería: agregados cuando hay consistencia transaccional clara.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Nest domain entity sin TypeORM ≈ Go struct domain puro. Value object Email class ≈ type Email struct + NewEmail. DDD aggregate root ≈ Order struct con métodos AddLine. Domain events ≈ struct + channel/NATS futuro.

---

## Ejemplos

### Ejemplo 1: Value object Money

```go
type Money struct {
    amount   int64  // cents
    currency string
}

func NewMoney(amount int64, currency string) (Money, error) {
    if currency == "" {
        return Money{}, errors.New("currency required")
    }
    return Money{amount: amount, currency: currency}, nil
}

func (m Money) Add(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, errors.New("currency mismatch")
    }
    return Money{m.amount + other.amount, m.currency}, nil
}
```

### Ejemplo 2: Entity Order

```go
type Order struct {
    id     OrderID
    items  []LineItem
    status OrderStatus
}

func (o *Order) AddItem(sku string, qty int, unit Money) error {
    if qty <= 0 {
        return ErrInvalidQuantity
    }
    o.items = append(o.items, LineItem{SKU: sku, Qty: qty, Unit: unit})
    return nil
}
```

### Ejemplo 3: Domain error

```go
var ErrInvalidQuantity = errors.New("invalid quantity")

func (o *Order) Submit() error {
    if len(o.items) == 0 {
        return errors.New("empty order")
    }
    o.status = OrderStatusSubmitted
    return nil
}
```


---

## Buenas prácticas

1. Paquete domain sin imports infra
2. Constructors NewX validan invariantes
3. Value objects para conceptos con reglas
4. Rich methods en entities
5. Unit tests puros dominio

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Gin tags en domain | Acoplamiento HTTP | DTOs en transport |
| Anemic domain | Lógica en service | Métodos en entity |
| Agregado sin root | Estado inconsistente | Mutar via root only |
| float64 para money | Rounding bugs | int64 cents + currency |

---

## Ejercicio guiado

1. Domain package Order + LineItem + Money.
2. AddItem, Submit con invariantes.
3. Unit tests table vacío, qty negativa, ok.
4. Sin imports gin/sql.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade domain event OrderSubmitted struct emitido en Submit().

---

## Recursos

- https://go.dev/doc/effective_go
- https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- https://martinfowler.com/bliki/DDD_Aggregate.html

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Domain sin deps infra
- [ ] Value objects con NewX

**Siguiente:** [Día 37 — Use cases](../dia-02/dia-02.md)
