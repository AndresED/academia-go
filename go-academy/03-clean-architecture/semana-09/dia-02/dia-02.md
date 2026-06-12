# Día 42 — Unit testing avanzado

**Módulo:** 03 Clean Architecture | **Semana:** 9 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Aplicar table-driven tests, subtests y testify assertions
- Usar mocks/fakes para ports en use cases
- Testear errores con errors.Is y edge cases
- Elevar calidad tests sobre nivel básico semana 3

---

## Teoría

**Table-driven tests** idiomáticos Go: slice structs `{name, input, want, wantErr}` + `t.Run(tt.name, func(t *testing.T){...})`. Subtests paralelos `t.Parallel()` donde seguro — acelera CI. Nest Jest `it.each` equivalente mental.

**testify/require** vs **assert**: require detiene subtest en fail — prefer en setup crítico. `assert.ErrorIs(t, err, ErrNotFound)` Go 1.13+. Comparar structs: `cmp.Diff` google/go-cmp con ignore unexported.

**Mocks**: genera con mockery/go mock desde interfaces ports — o **fakes** manuales in-memory más legibles para repos. FakeUserRepo map[string]User — sufficient mayoría casos. Evita mock excesivo value objects puros.

**Golden files**: output esperado en testdata/*.golden — útil serializers. `-update` flag regenera. Snapshot testing Jest ≈ golden files.

Coverage: `go test -coverprofile=coverage.out` — target 80% domain/application, no obsesión 100% handlers boilerplate. `-race` siempre CI. Fuzzing `testing.F` Go 1.18+ para parsers inputs.

Test naming: `TestCreateUser_EmailTaken_ReturnsConflict`. Arrange-Act-Assert claro. No sleep — sync explícito. Build tags `//go:build integration` separa suites.

Table-driven tests con subtests `t.Run(name, ...)`. Mocks con testify/mock o hand-rolled fakes. Testea comportamiento, no implementación — verifica outputs y errores.

Coverage útil en domain y use cases >80%; handlers con httptest. No persigas 100% en código boilerplate.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Jest describe/it ≈ TestX + t.Run. jest.mock ≈ fake repo manual o mockery. expect().toEqual ≈ cmp.Diff/cmp.Equal. @nestjs/testing Test.createTestingModule ≈ manual inject fakes en Go sin framework.

---

## Ejemplos

### Ejemplo 1: Table-driven

```go
func TestCreateUser(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr error
    }{
        {"ok", "a@b.com", nil},
        {"invalid", "bad", ErrInvalidEmail},
        {"taken", "dup@b.com", ErrConflict},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            uc := NewCreateUser(fakeRepo{dup: "dup@b.com"}, fakeHasher{})
            _, err := uc.Execute(context.Background(), CreateUserCommand{Email: tt.email})
            if !errors.Is(err, tt.wantErr) {
                t.Fatalf("got %v want %v", err, tt.wantErr)
            }
        })
    }
}
```

### Ejemplo 2: Fake repo

```go
type fakeUserRepo struct {
    users map[string]domain.User
}

func (f *fakeUserRepo) Create(ctx context.Context, u domain.User) error {
    if _, ok := f.users[u.Email]; ok {
        return domain.ErrConflict
    }
    f.users[u.Email] = u
    return nil
}
```

### Ejemplo 3: go-cmp diff

```go
if diff := cmp.Diff(want, got); diff != "" {
    t.Fatalf("mismatch (-want +got):
%s", diff)
}
```


---

## Buenas prácticas

1. Table-driven + t.Run subtests
2. Fakes preferibles a mocks complejos
3. errors.Is para assert errores
4. go test -race en CI
5. Separar unit vs integration tags

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Test global state | Flaky parallel | Inject deps per test |
| time.Sleep sync | Flaky CI | Channels or fakes |
| Assert err.Error string | Frágil | errors.Is |
| Mock domain entities | Over-mocking | Test domain puro |

---

## Ejercicio guiado

1. Table tests CreateUser 5 casos.
2. fakeUserRepo + fakeHasher.
3. go-cmp en domain Money tests.
4. -race en CI Makefile target.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Fuzz test parser email o slug validator semana 6.

---

## Recursos

- https://go.dev/doc/tutorial/add-a-test
- https://github.com/stretchr/testify
- https://github.com/google/go-cmp

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Table-driven subtests
- [ ] Fakes para ports

**Siguiente:** [Día 43 — Integration tests](../dia-03/dia-03.md)
