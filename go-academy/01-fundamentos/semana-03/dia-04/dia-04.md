# Día 14 — Table-driven tests

**Módulo:** 01 Fundamentos | **Semana:** 3 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Dominar el patrón table-driven como estándar del equipo
- Combinar subtests, parallel y cleanup en tablas
- Testear errores y panics de forma tabular
- Generar casos edge sistemáticamente

---

## Teoría

El patrón **table-driven** escala cuando la lógica bajo test es pura y combinatoria: validadores, parsers, pricing rules, mappers DTO↔domain. Una tabla centraliza casos y evita copy-paste de tests casi idénticos — mantenimiento similar a parametrized tests en Jest pero nativo.

Struct de caso típico incluye `name string` (obligatorio para `-run`), inputs, expected outputs, y flags `wantErr bool` o `errIs error`. Usa nombres de caso legibles: `empty_email`, `unicode_name`, `max_int_overflow`. En code review, añadir caso es añadir fila — baja fricción.

**Subtests** (`t.Run`) dan aislamiento: un fallo no aborta otros casos (salvo que uses Fatal en loop padre). Puedes marcar casos lentos con skip: `if testing.Short() && tc.slow { t.Skip() }` — `go test -short` en CI rápido. Parallel por fila: `t.Parallel()` dentro del subtest.

Setup/teardown por fila: cuando casos necesitan DB o archivos temp, usa `t.Cleanup` dentro del subtest, no global. Evita compartir mutable state entre filas. Para golden files (output esperado en archivo), tabla referencia path — patrón común en compilers y serializers.

Testear **errors**: `wantErr: true` + `errors.Is(got, ErrX)`. Para errores parciales, `wantErrContains: "sku"`. No compares mensajes completos de errors envueltos — frágil. Tabla puede incluir `setup func(t *testing.T) context` para contextos por caso.

Fuzzing (Go 1.18+): complemento a tablas — `func FuzzParse(f *testing.F)` con seed corpus. Tablas documentan casos conocidos; fuzz encuentra edge desconocidos. En backend, fuzz tags JSON y parsers de query params.

Naming y mantenimiento: cuando una tabla crece, agrupa por archivo `testdata/` o constantes de casos reutilizables entre tests. En PRs, exige que cada bugfix incluya fila nueva en tabla — regresión documentada. Es el equivalente Go de "test per bug" en Jest, pero más visible porque el caso queda en la tabla como especificación ejecutable.

Integración CI: exporta `-json` en pipelines para reportes JUnit con gotestsum. Las tablas largas no deben duplicar setup costoso — usa `t.Parallel()` solo cuando cada fila es independiente y el setup es barato o movido a `TestMain` con contenedor compartido.

---

## Comparación con TypeScript

`it.each([[a,b,expected]])` ≈ slice + t.Run. `@ParameterizedTest` JUnit ≈ table-driven. Snapshot testing ≈ golden files + cmp.Diff. describe.each Nest no aplica — loops explícitos.

---

## Ejemplos

### Ejemplo 1: Tabla completa

```go
func TestDiscount(t *testing.T) {
    tests := []struct {
        name    string
        total   int64
        tier    string
        want    int64
        wantErr bool
    }{
        {"no tier", 1000, "", 1000, false},
        {"gold 10pct", 1000, "gold", 900, false},
        {"invalid tier", 1000, "x", 0, true},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := ApplyDiscount(tt.total, tt.tier)
            if tt.wantErr {
                if err == nil { t.Fatal("expected error") }
                return
            }
            if err != nil { t.Fatal(err) }
            if got != tt.want { t.Fatalf("got %d want %d", got, tt.want) }
        })
    }
}
```

### Ejemplo 2: Parallel por fila

```go
t.Run(tt.name, func(t *testing.T) {
    t.Parallel()
    // test body
})
```

### Ejemplo 3: Golden file pattern

```go
// compare output with testdata/expected.json
// go test -update para regenerar (manual flag)
```


---

## Buenas prácticas

1. Campo name en cada fila — obligatorio
2. Tablas legibles: una responsabilidad por Test function
3. Errores con wantErr + errors.Is, no string match
4. Extrae builder de casos si tabla >20 filas
5. Documenta casos business-critical en comment

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| t.Fatal en loop padre | Aborta todos subtests | Fatal solo dentro t.Run |
| Tabla ilegible gigante | Mantenimiento imposible | Split por categoría |
| Comparar floats con == | Flaky | Usa epsilon o enteros centavos |
| Shared mutable setup | Race en parallel | Setup por subtest |

---

## Ejercicio guiado

1. Refactoriza tests sueltos de ValidatePassword a table-driven (≥10 filas).
2. Añade casos unicode, boundary 8 chars, solo números.
3. Marca 2 casos t.Parallel().
4. Integra errors.Is para nuevo ErrWeakPassword.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Genera casos boundary para int64 cents: 0, max, overflow al sumar — tabla + test property-style.

---

## Recursos

- https://go.dev/wiki/TableDrivenTests
- https://go.dev/doc/tutorial/add-a-test
- https://pkg.go.dev/testing#T.Run

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Tabla con name y wantErr
- [ ] Subtests aislados correctamente

**Siguiente:** [Día 15 — Benchmarks intro](../dia-05/dia-05.md)
