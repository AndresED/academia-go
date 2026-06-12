# Día 09 — Interfaces implícitas

**Módulo:** 01 Fundamentos | **Semana:** 2 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Comprender satisfaction implícita de interfaces en Go
- Diseñar interfaces pequeñas orientadas al consumidor
- Aplicar interfaces en ports de repositorios y servicios
- Evitar interfaces prematuras y acoplamiento a detalles

---

## Teoría

En Go, **no declaras que implementas una interface** — si tu tipo tiene los métodos requeridos, la implementa implícitamente. `type Reader interface { Read(p []byte) (n int, err error) }` es satisfecha por `*os.File`, `bytes.Buffer`, `http.Response.Body`, etc., sin import común de contrato. Para quien viene de NestJS (`implements IUserRepository`), esto invierte el control: el consumidor define la interfaz mínima que necesita.

Principio **"accept interfaces, return structs"**: funciones y constructores aceptan dependencias como interfaces (ports); retornan tipos concretos cuando no hay razón para abstraer. En clean architecture, `UserRepository` interface vive en domain/application; `PostgresUserRepo` struct en infrastructure — igual que TS, pero la implementación no lleva anotación explícita.

Interfaces **pequeñas** (1-3 métodos) son idiomáticas: `io.Reader`, `io.Writer`, `fmt.Stringer`. Componer interfaces grandes dificulta mocks y evolución. Si necesitas 10 métodos, probablemente son 3 interfaces segregadas (Interface Segregation de SOLID). En tests, genera mocks con mockery o hand-written fakes que implementen solo lo necesario.

El valor **nil en interfaces** es sutil: una interface nil (`var r io.Reader`) es nil; una interface con tipo concreto nil pero valor nil (`var p *bytes.Buffer; var r io.Reader = p`) **no es nil** — tiene type info. Comparar `r == nil` falla en el segundo caso. En DI y handlers, retornar `(nil, nil)` de un método que retorna interface puede causar bugs si el caller solo chequea err.

Empty interface **`any`** (alias de `interface{}`) acepta todo — equivalente loose a TS `unknown` mal usado. Úsalo en fronteras JSON genéricas, no en dominio. Generics (Go 1.18+) reducen necesidad de `any` en colecciones tipadas. En NestJS usas genéricos `<T>`; en Go combina generics para algoritmos y interfaces para comportamiento polimórfico.

Testing y mocks: interfaces definidas junto al **consumidor** (package que usa), no junto al productor — evita import cycles y interfaces infladas. `//go:generate mockery` escanea interfaces en el paquete. En integración, reemplaza adapter con fake in-memory que implementa los mismos métodos.

---

## Comparación con TypeScript

No `implements` keyword — duck typing estático en compile-time. `interface IUserRepo` definida donde se usa, no en infra. Nil interface gotcha no existe en TS igual. `any` ≈ `unknown` sin narrowing obligatorio — evita en domain. Structural typing similar a TS pero solo por métodos, no propiedades.

---

## Ejemplos

### Ejemplo 1: Interface pequeña consumer-side

```go
type UserReader interface {
    FindByEmail(ctx context.Context, email string) (*User, error)
}

func NotifyUser(r UserReader, email string) error {
    u, err := r.FindByEmail(context.Background(), email)
    if err != nil { return err }
    return send(u)
}
```

### Ejemplo 2: Satisfacción implícita

```go
type MemoryRepo struct{ users map[string]User }

func (m *MemoryRepo) FindByEmail(ctx context.Context, email string) (*User, error) {
    u, ok := m.users[email]
    if !ok { return nil, ErrNotFound }
    return &u, nil
}
// MemoryRepo implementa UserReader sin declararlo
```

### Ejemplo 3: Nil interface trap

```go
var buf *bytes.Buffer
var r io.Reader = buf
fmt.Println(r == nil) // false — typed nil
```


---

## Buenas prácticas

1. Define interfaces en el paquete que las consume
2. Mantén interfaces de 1-3 métodos cuando sea posible
3. Retorna structs concretos desde constructors públicos
4. Documenta si métodos permiten nil receivers
5. Usa var _ Interface = (*Concrete)(nil) en tests de compile-time

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Concrete no assignable to interface | Métodos en pointer, pasas value | Usa pointer o ajusta method set |
| Typed nil interface | Retorno (*T)(nil) como interface | Retorna nil interface explícito o error |
| Interface demasiado grande | Mock de 20 métodos | Segrega interfaces |
| Empty interface en dominio | Pierdes type safety | Structs tipados o generics |

---

## Ejercicio guiado

1. Define `PaymentProcessor` con `Charge(ctx, amount Cents) error`.
2. Implementa `StripeProcessor` (fake) y `ManualProcessor`.
3. Use case `Checkout` acepta `PaymentProcessor` interface.
4. Test con fake que registra llamadas — sin librerías mock externas.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Refactoriza repo concreto a interface + fake; verifica compile-time con `var _ Repo = (*FakeRepo)(nil)`.

---

## Recursos

- https://go.dev/tour/methods/9
- https://go.dev/doc/effective_go#interfaces
- https://go.dev/wiki/CodeReviewComments#interfaces

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Defino interfaces del lado consumidor
- [ ] Entiendo typed nil en interfaces

**Siguiente:** [Día 10 — Interface composition](../dia-05/dia-05.md)
