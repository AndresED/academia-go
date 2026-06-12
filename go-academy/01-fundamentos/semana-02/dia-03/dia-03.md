# Día 08 — Punteros

**Módulo:** 01 Fundamentos | **Semana:** 2 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Entender punteros, direcciones y operador `&` y `*` en Go
- Diferenciar nil pointer de zero value structs
- Usar punteros para mutación, structs grandes y optional fields
- Evitar fugas de punteros a stack en APIs públicas sin documentar

---

## Teoría

Un **puntero** almacena la dirección de memoria de un valor: `var p *int`. El operador `&` toma la dirección (`&x`); `*` dereferencia (`*p`). Go no tiene aritmética de punteros — no puedes incrementar punteros como en C. Para backend engineers, punteros son el mecanismo para mutación compartida, campos opcionales (`*string` = nullable) y structs grandes pasados sin copy costoso.

**Nil** es el zero value de punteros, slices, maps, channels, interfaces y funciones. Dereferenciar puntero nil causa **panic** — no hay NullPointerException catchable. Patrón defensivo: chequear `if p != nil` antes de `*p`, o diseñar APIs que nunca expongan punteros nil sin contrato. En JSON, `omitempty` con punteros distingue ausencia de valor presente vacío.

Go usa **escape analysis**: el compilador decide si una variable vive en stack o heap. Retornar `&localVar` es seguro — Go escapa a heap automáticamente. No necesitas `new()` salvo estilo: `new(int)` retorna `*int` zero-valued. `make()` es solo para slices, maps y channels. Confundir `new` vs `make` es error clásico de quien viene de C/Java.

Punteros vs valores en **API design**: parámetros `func Update(u *User)` permiten mutación y nil checks; retornos `*User` señalan optional o heap allocation. Algunos equipos prefieren retornar `(User, bool)` en lugar de `(*User, error)` para evitar nil — elige consistencia. En protobuf/gRPC, optional fields generan punteros en Go structs generados.

En NestJS pasas objetos por referencia siempre (semántica de objetos). En Go, el default es copy — punteros son opt-in conscientes. Slices y maps ya son headers con puntero interno: pasar `[]Item` no copia el backing array completo, pero sí el header (3 words). Documenta qué mutaciones son visibles al caller.

Seguridad y concurrencia: compartir structs mutables via punteros entre goroutines requiere sincronización (mutex, channels). Punteros a loop variables eran trampa pre-Go 1.22; desde 1.22 cada iteración crea variable nueva, pero sigue siendo buena práctica copiar en closures explícitamente en código legacy.

---

## Comparación con TypeScript

`*T` ≈ referencia mutable opcional. No hay `null` en tipos por valor — usa puntero o sql.NullString. `&`/`/` no existen — solo `&` y `*`. Optional chaining `?.` no existe: chequea nil. `new T()` en TS ≠ `new(T)` en Go (heap int zero).

---

## Ejemplos

### Ejemplo 1: Básico y nil check

```go
func deref(p *int) (int, error) {
    if p == nil {
        return 0, errors.New("nil pointer")
    }
    return *p, nil
}
```

### Ejemplo 2: Optional field JSON

```go
type UpdateProfile struct {
    Name  *string `json:"name,omitempty"`
    Bio   *string `json:"bio,omitempty"`
}
```

### Ejemplo 3: Retorno heap seguro

```go
func NewConfig() *Config {
    c := Config{Timeout: 30}
    return &c // escapa a heap
}
```


---

## Buenas prácticas

1. Chequea nil en fronteras de paquete cuando aceptas punteros
2. Usa punteros para optional en PATCH partial updates
3. Prefiere value semantics para domain primitives pequeños
4. No retornes punteros a variables locales sin entender escape (Go lo maneja, pero sé explícito)
5. Evita `**T` salvo estructuras muy específicas — simplifica

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| panic: nil pointer dereference | Deref sin check | Guard `if p == nil` |
| Confundir nil slice y nil pointer | Semántica distinta en JSON | Documenta contrato API |
| Puntero a variable de loop en goroutine | Captura incorrecta (pre-1.22) | Copia valor antes del go |
| Usar new para slice | new no crea slice usable | Usa make([]T, n) |

---

## Ejercicio guiado

1. Función `ParseOptionalInt(s *string) (*int, error)` — nil input → nil output.
2. Handler simulado que aplica PATCH con campos opcionales en struct.
3. Test: nil, empty string, valid number.
4. `go vet` y explica escape analysis de `NewConfig` con `go build -gcflags=-m`.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa linked list `PushFront`/`PopFront` con punteros sin container/list — compara complejidad con TS.

---

## Recursos

- https://go.dev/tour/moretypes/1
- https://go.dev/doc/faq#Pointers
- https://go.dev/ref/spec#Pointer_types

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Distingo nil pointer de zero value
- [ ] Uso punteros para campos opcionales

**Siguiente:** [Día 09 — Interfaces implícitas](../dia-04/dia-04.md)
