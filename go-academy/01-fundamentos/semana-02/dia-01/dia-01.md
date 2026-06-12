# Día 06 — Structs

**Módulo:** 01 Fundamentos | **Semana:** 2 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir structs como unidad de agregación de datos en Go
- Usar tags struct para serialización JSON y mapeo ORM
- Aplicar embedding para composición sin herencia clásica
- Modelar entidades de dominio con structs inmutables cuando aplique

---

## Teoría

Los **structs** son el mecanismo principal para agrupar campos relacionados en Go. A diferencia de las clases de TypeScript, un struct no declara comportamiento en la misma unidad sintáctica — los métodos se definen aparte con receivers. Para un backend engineer acostumbrado a DTOs y entities en NestJS, un struct equivale a una clase solo-datos, pero con layout de memoria predecible y sin herencia: la composición reemplaza la jerarquía.

Un struct se declara con `type Nombre struct { Campo Tipo }`. Los campos exportados (MixedCaps) son visibles fuera del paquete; los privados (camelCase) encapsulan detalles internos. En APIs REST, los DTOs de request/response suelen ser structs con tags `json:"email"` que controlan el nombre en wire format — similar a `@Expose()` o `@JsonProperty()` pero declarado en el tipo, no con decoradores runtime.

Los **struct tags** son metadatos en backticks interpretados por reflexión en `encoding/json`, validadores, ORMs como sqlx/gorm. Ejemplo: `` `json:"user_id" db:"user_id" validate:"required,uuid"` ``. En NestJS separas DTO con class-validator; en Go muchas validaciones viven en tags + librería (go-playground/validator) o en funciones puras del dominio — preferible en arquitectura hexagonal.

El **embedding** (campos anónimos) promueve composición: `type Admin struct { User; Role string }` eleva métodos y campos de `User` al namespace de Admin para resolución de métodos, pero no es herencia polimórfica. Para interfaces, Admin sigue necesitando satisfacer contratos explícitamente. Este patrón aparece en middleware chains, configuración anidada y wrappers de logging.

Structs son **por valor** por defecto: asignar o pasar a función copia bytes (salvo slices, maps, pointers dentro). Para entidades mutables compartidas usa punteros `*User`; para value objects pequeños (`Money`, `Email`) el copy es deseable. En handlers HTTP, recibir `CreateUserRequest` por valor evita mutaciones accidentales del payload parseado.

Zero value de struct: todos los campos a zero value. Un `var u User` es usable sin constructor — no hay `new User()` obligatorio. Factories idiomáticas: `func NewUser(email string) (*User, error)` validan invariantes antes de retornar puntero. Alinea con constructores privados + factory en DDD que ya practicas en TS.

---

## Comparación con TypeScript

`type User struct` ≈ `interface User` + `class User implements` sin métodos inline. No hay `constructor` keyword: usa literals `User{Email: "a@b.c"}` o factories. Embedding ≈ mixin estático, no `extends`. Decorators Nest → struct tags + funciones. `Partial<User>` no existe nativamente: punteros en campos opcionales o tipos separados.

---

## Ejemplos

### Ejemplo 1: Struct básico con tags JSON

```go
type User struct {
    ID        int64     `json:"id"`
    Email     string    `json:"email"`
    CreatedAt time.Time `json:"created_at"`
    active    bool      // no exportado, omitido en JSON
}
```

### Ejemplo 2: Literal y factory

```go
func NewUser(email string) (*User, error) {
    if email == "" {
        return nil, errors.New("email required")
    }
    return &User{Email: email, CreatedAt: time.Now()}, nil
}
```

### Ejemplo 3: Embedding

```go
type Address struct {
    City string
}
type Customer struct {
    Name string
    Address // promoted fields: City
}
```


---

## Buenas prácticas

1. Usa nombres de campo exportados solo si forman parte del contrato público del paquete
2. Prefiere factories que validen invariantes sobre structs construidos en cualquier sitio
3. Documenta tags JSON/db en DTOs de frontera; mantén domain entities sin tags de infra
4. Embedding con moderación — profundidad >2 dificulta navegación del código
5. Separa Request/Response DTOs de entidades de dominio aunque compartan campos

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Campo no aparece en JSON | Campo no exportado (minúscula) | Capitaliza el nombre del campo |
| Tag mal formado | Backticks incorrectos o comillas sin escape | Valida tags con linters o tests de marshal |
| Mutación accidental por puntero compartido | Slice/map interno compartido entre copias | Copia defensiva o inmutabilidad |
| Confundir embedding con herencia | Esperar polimorfismo automático | Usa interfaces explícitas |

---

## Ejercicio guiado

1. Módulo `go-academy-w2d1`.
2. Define `Product` (SKU, Name, PriceCents int64, Tags []string) con tags JSON.
3. Implementa `NewProduct` validando SKU no vacío y price >= 0.
4. `main` crea productos, marshal a JSON pretty, unmarshal de vuelta.
5. Añade `CatalogItem` embebiendo `Product` con campo `Stock int`.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Modela `OrderLine` y `Order` con embedding; calcula `Subtotal()` sin floats — solo centavos int64.

---

## Recursos

- https://go.dev/tour/methods/1
- https://go.dev/doc/effective_go#structs
- https://go.dev/blog/laws-of-reflection

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Diferencio struct por valor vs puntero
- [ ] Uso tags json correctamente

**Siguiente:** [Día 07 — Métodos/receivers](../dia-02/dia-02.md)
