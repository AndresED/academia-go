# Día 13 — Testing básico

**Módulo:** 01 Fundamentos | **Semana:** 3 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Escribir tests con `testing` package y convención `TestXxx`
- Usar `t.Run`, helpers y `t.Helper()`
- Aplicar table-driven tests para casos múltiples
- Ejecutar tests con coverage y flags útiles

---

## Teoría

Go incluye testing en stdlib: archivo `foo_test.go`, `func TestFoo(t *testing.T)`. Ejecuta con `go test ./...`. No hay Jest/Vitest separado — el toolchain es el runner. Para backend engineers, tests viven junto al código (`user_test.go` junto a `user.go`) o en paquete `_test` para black-box.

Estructura mínima: **Arrange** (setup), **Act** (ejecutar), **Assert** (comparar). Usa `t.Fatalf` para fallos que invalidan el resto del test. `t.Error` acumula fallos. `t.Parallel()` marca tests paralelizables — cuidado con estado global compartido. En CI, `go test -race ./...` detecta data races.

**Table-driven tests** son el patrón dominante: slice de structs `{name, input, want, wantErr}` iterado con `t.Run(tc.name, ...)`. Subtests dan output legible y permiten `-run TestFoo/invalid_email`. Equivalente a `it.each` en Jest pero sin librería externa.

Helpers: `func setupDB(t *testing.T) *sql.DB { t.Helper(); ... }` — `t.Helper()` excluye el helper del stack trace de fallo. `t.Cleanup(func(){ ... })` registra teardown — similar a `afterEach`. Para HTTP, `httptest.NewRecorder` y `httptest.NewServer` simulan requests sin levantar puerto real.

Assertions: stdlib no tiene `assert.Equal` — usa `if got != want { t.Errorf(...) }` o testify (`require`, `assert`) si el equipo lo adopta. Effective Go prefiere explícito sin magia. Compara structs con `cmp.Diff` (google/go-cmp) en campos complejos.

Coverage: `go test -cover ./...` — apunta a 70-80% en domain/application, no obsesión con 100% en handlers boilerplate. `-coverprofile=c.out` + `go tool cover -html=c.out`. Tests de integración (DB real) en package separado con build tag `//go:build integration`.

Mocking sin framework: define interface pequeña en consumer y fake in-memory en `_test.go`. `testify/mock` genera expectativas si el equipo lo adopta, pero muchos codebases Go senior prefieren fakes legibles. En Nest `@nestjs/testing` crea módulo DI; en Go pasas fake repo al constructor del service bajo test — wiring explícito y rápido.

---

## Comparación con TypeScript

`TestXxx(t *testing.T)` ≈ `describe/it` sin framework obligatorio. `t.Run` ≈ nested describe. `t.Helper` ≈ stack trace limpio. testify ≈ jest matchers opcional. No mock framework built-in — interfaces + fakes. `beforeEach` → setup func + t.Cleanup.

---

## Ejemplos

### Ejemplo 1: Test básico

```go
func TestAdd(t *testing.T) {
    got := Add(2, 3)
    if got != 5 {
        t.Fatalf("got %d want 5", got)
    }
}
```

### Ejemplo 2: Subtest

```go
func TestParseEmail(t *testing.T) {
    tests := []struct{ in, want string; ok bool }{
        {"a@b.co", "a@b.co", true},
        {"bad", "", false},
    }
    for _, tt := range tests {
        t.Run(tt.in, func(t *testing.T) {
            got, err := ParseEmail(tt.in)
            if tt.ok && err != nil { t.Fatal(err) }
        })
    }
}
```

### Ejemplo 3: httptest

```go
func TestHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/health", nil)
    rec := httptest.NewRecorder()
    HealthHandler(rec, req)
    if rec.Code != 200 { t.Fatalf("status %d", rec.Code) }
}
```


---

## Buenas prácticas

1. Nombra tests descriptivamente: TestCreateUser_InvalidEmail
2. Table-driven para ≥3 casos similares
3. Usa t.Parallel solo sin estado compartido
4. t.Helper en todos los helpers de test
5. Separa unit (rápidos) de integration (build tags)

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Test sin assert real | Test pasa siempre | Verifica got vs want |
| Estado global mutado | Flaky en parallel | Aisla o no uses Parallel |
| Olvidar t.Fatal en err | Nil pointer después | Fatalf en setup errors |
| Tests en package incorrecto | Acceso vs black-box | Elige package foo vs foo_test |

---

## Ejercicio guiado

1. Implementa `ValidatePassword` (min 8, una mayúscula, un dígito).
2. Table-driven test ≥6 casos con t.Run.
3. Benchmark opcional BENCHMARK password len.
4. `go test -v -cover ./...` — screenshot o log coverage.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Test HTTP handler completo con httptest: headers, body JSON, status — sin Gin aún.

---

## Recursos

- https://go.dev/doc/tutorial/add-a-test
- https://pkg.go.dev/testing
- https://go.dev/doc/effective_go#testing

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Escribí table-driven tests
- [ ] Usé httptest para handler

**Siguiente:** [Día 14 — Table-driven tests](../dia-04/dia-04.md)
