# Día 07 — Métodos/receivers

**Módulo:** 01 Fundamentos | **Semana:** 2 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir métodos con receivers por valor y por puntero
- Elegir cuándo usar `(t T)` vs `(t *T)` según mutación y tamaño
- Implementar métodos sobre tipos definidos en el mismo paquete
- Relacionar métodos con interfaces implícitas del ecosistema Go

---

## Teoría

Los **métodos** en Go son funciones con un receiver: `func (u User) FullName() string`. El receiver puede ser valor `(u User)` o puntero `(u *User)`. No existen métodos a nivel de paquete sueltos con receiver — siempre están ligados a un tipo. En NestJS los métodos viven en clases `@Injectable()`; en Go distribuyes comportamiento entre structs de dominio, servicios (structs con deps) y funciones puras.

Regla práctica de **pointer receiver**: usa `*T` cuando el método muta el struct, cuando el struct es grande (evitar copy), o cuando consistencia exige que todos los métodos del tipo usen pointer receiver (convención de equipo). Value receiver `(t T)` para tipos pequeños inmutables (`Money`, `UUID` wrapper) donde el copy es barato y la semántica es funcional.

Go permite definir métodos sobre **cualquier tipo nombrado** del paquete, incluso alias: `type UserID int64` puede tener métodos. No puedes añadir métodos a tipos de otro paquete (`int`, `string`). Esto fomenta wrapper types para type safety — equivalente a branded types en TS (`type UserId = string & { __brand: 'UserId' }`).

La ** tabla de métodos** se determina en compile-time según el receiver declarado. Un valor `T` puede llamar métodos con receiver `*T` porque el compilador toma la dirección automáticamente (`(&v).Save()`). Inverso: puntero `*T` llama value receivers. Pero interfaces: si solo `*User` implementa `Saver`, un `User` valor no satisface la interfaz — trampa común al migrar desde OOP.

Organización en servicios backend: struct `UserService` con deps `repo UserRepository` y métodos `Create(ctx, cmd) (*User, error)`. Los métodos del dominio (`Order.ApplyDiscount`) permanecen en entities; los use cases orquestan. Evita structs "God object" con 30 métodos — divide por agregado o por capa como en Nest modules.

Testing: métodos con deps inyectadas en el struct facilitan mocks via interfaces pequeñas. Table-driven tests invocan el mismo método con distintos estados del receiver. Benchmarks comparan value vs pointer receiver en hot paths — diferencia visible en structs >128 bytes.

---

## Comparación con TypeScript

`(u *User) Save()` ≈ `class User { save() {} }`. No hay `this` explícito — receiver es el nombre que elijas. Static methods → funciones package-level. `@Injectable class` con métodos → struct service + constructor. Interface implementation es implícita: no escribes `implements`.

---

## Ejemplos

### Ejemplo 1: Value vs pointer receiver

```go
type Counter struct{ n int }

func (c Counter) Value() int { return c.n }       // no muta
func (c *Counter) Inc() { c.n++ }                 // muta

func demo() {
    c := Counter{}
    c.Inc() // OK: Go pasa &c
    fmt.Println(c.Value())
}
```

### Ejemplo 2: Método en tipo alias

```go
type Money int64

func (m Money) Cents() int64 { return int64(m) }
func (m Money) String() string {
    return fmt.Sprintf("$%.2f", float64(m)/100)
}
```

### Ejemplo 3: Service struct

```go
type UserService struct {
    repo UserRepository
}

func (s *UserService) GetByID(ctx context.Context, id int64) (*User, error) {
    return s.repo.FindByID(ctx, id)
}
```


---

## Buenas prácticas

1. Sé consistente: si un método usa pointer receiver, considera todos en *T
2. Métodos de mutación siempre en pointer receiver
3. Mantén receivers con nombres cortos estándar (1-2 letras del tipo)
4. Dominio rico: métodos en entities; orquestación en services/use cases
5. Evita métodos que retornen error en tipos value pequeños — usa funciones

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Mutación no persiste | Value receiver copia struct | Usa pointer receiver |
| `*T` no implementa interface con valor | Set de métodos en puntero | Pasa `&v` o cambia a value receivers |
| Nil pointer receiver | Llamada en interface nil | Guard clause `if u == nil { return ... }` |
| Receiver name sombrea package | Receiver `user` confunde con tipo | Usa `u` para User |

---

## Ejercicio guiado

1. Paquete `wallet` con `Wallet` (balance int64 centavos).
2. Métodos: `Deposit`, `Withdraw`, `Balance` — Withdraw retorna error si insuficiente.
3. Tests table-driven para casos válidos e invalid.
4. Benchmark `BenchmarkWithdraw` value vs pointer (comenta resultado).

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa `type Stack[T any]` con métodos Push/Pop/Peek usando generics — compara con Array en TS.

---

## Recursos

- https://go.dev/tour/methods/4
- https://go.dev/doc/effective_go#methods
- https://go.dev/ref/spec#Method_sets

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Sé elegir value vs pointer receiver
- [ ] Entiendo method sets e interfaces

**Siguiente:** [Día 08 — Punteros](../dia-03/dia-03.md)
