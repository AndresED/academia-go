# Día 02 — Variables, tipos primitivos y constantes

**Módulo:** 01 Fundamentos | **Semana:** 1 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Declarar variables con `var`, `:=` y `const` de forma idiomática
- Dominar tipos primitivos, zero values y conversiones explícitas
- Entender cuándo usar inferencia de tipos vs declaración explícita
- Aplicar convenciones de naming exportado vs no exportado

---

## Teoría

Go es un lenguaje de **tipado estático fuerte**: el compilador conoce el tipo de cada variable en tiempo de compilación y rechaza asignaciones incompatibles. Para un backend engineer que viene de TypeScript, esto se siente como TS en modo `strict` permanente, pero sin `any` implícito ni coerciones silenciosas entre tipos numéricos.

Existen tres mecanismos principales de declaración. **`var nombre tipo`** permite declarar a nivel de paquete o función con zero value automático. **`nombre := valor`** (short declaration) infiere el tipo y solo funciona dentro de funciones; es la forma más común en código interno. **`const`** define valores inmutables evaluados en compile-time; úsalos para configuración fija, límites de negocio o claves de contexto que no deben mutar.

Los **tipos primitivos** cubren bool, string, enteros con signo (`int`, `int8`…`int64`), sin signo (`uint`, `byte`=`uint8`, `rune`=`int32`), flotantes (`float32`, `float64`) y complejos. En backend, `int` y `int64` son los más frecuentes para contadores e IDs; `float64` para métricas; `string` es inmutable y UTF-8 nativo — no confundas bytes (`[]byte`) con caracteres (`rune`).

El concepto de **zero value** es central: toda variable declarada sin inicializar toma un valor por defecto (`0`, `0.0`, `""`, `false`, `nil`). No existe `undefined` ni `null` genérico como en JS. Esto elimina clases enteras de bugs de referencias no inicializadas, pero obliga a ser explícito cuando "ausencia de valor" es semántica (`*T`, `sql.NullString`, punteros).

Las **conversiones son siempre explícitas**: `float64(entero)` — Go no promociona tipos automáticamente. En APIs y persistencia esto fuerza contratos claros: un `int32` de protobuf no es intercambiable con `int` sin conversión consciente. Para constantes tipadas, `const ms = 500 * time.Millisecond` delega el tipo al contexto de uso.

Convención de estilo: identificadores exportados (`UsuarioID`) vs privados (`usuarioID`). El compilador, no un keyword `export`, controla visibilidad. En servicios NestJS sueles exportar desde `index.ts`; en Go la capitalización es la frontera del paquete.

---

## Comparación con TypeScript

En TypeScript, `let x = 10` infiere `number` y puedes reasignar tipos incompatibles con trucos. En Go, `x := 10` fija `int` (o `int64` según plataforma) de forma permanente. No hay `undefined`: compara con zero values o punteros. `const` en Go es compile-time; para config runtime usa variables o `os.Getenv`. Union types no existen: modela variantes con structs, interfaces o generics desde Go 1.18.

---

## Ejemplos

### Ejemplo 1: Declaración y zero values

```go
package main

import "fmt"

func main() {
    var contador int           // 0
    nombre := "Andrés"         // inferido string
    const MaxRetries = 3

    var activo bool            // false
    fmt.Println(contador, nombre, activo, MaxRetries)
}
```

### Ejemplo 2: Conversiones explícitas

```go
package main

import "fmt"

func main() {
    var entero int32 = 42
    flotante := float64(entero)
    fmt.Printf("tipo: %T valor: %v\n", flotante, flotante)
}
```

### Ejemplo 3: Bloque var agrupado

```go
package main

import (
    "time"
)

var (
    DefaultTimeout = 30 * time.Second
    ServiceName    = "user-api"
)

func main() {}
```


---

## Buenas prácticas

1. Prefiere `:=` dentro de funciones cuando el tipo es obvio por el valor asignado
2. Usa bloques `var (...)` para configuración a nivel de paquete legible
3. Reserva `const` para valores que nunca cambian; evita `const` para structs complejos
4. Sé explícito con tipos en fronteras de API (HTTP, DB, protobuf)
5. No abuses de `iota` hasta entender enums en Go — empieza con constantes nombradas

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| `:= fuera de funciones` | Short declaration solo en funciones | Usa `var` a nivel de paquete |
| `cannot use x (type int) as float64` | Sin coerción implícita | Convierte con `float64(x)` |
| Variable sombreada con `:=` | Redeclaras en mismo scope | Usa `=` para reasignar |
| Confundir `byte` y `rune` | UTF-8 vs carácter Unicode | Itera strings con `range` conscientemente |

---

## Ejercicio guiado

1. Crea módulo `go-academy-w1d2`.
2. En `main.go`, declara variables para un usuario: ID (`int64`), email (`string`), activo (`bool`), score (`float64`).
3. Imprime zero values antes de asignar y valores finales después.
4. Añade función `toPercentage(score float64) int` que convierta 0.0–1.0 a 0–100 con conversión explícita.
5. Ejecuta `go fmt`, `go vet`, `go run .`.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa validador de email sin regex externa: longitud mínima, contiene `@`, no empieza/termina con `@`. Documenta edge cases en `NOTES.md`.

---

## Recursos

- https://go.dev/ref/spec#Variables
- https://go.dev/tour/basics/1
- https://go.dev/doc/effective_go#names

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Entiendo zero values
- [ ] Sé cuándo usar var vs :=

**Siguiente:** [Día 03 — Funciones y valores de retorno múltiples](../dia-03/dia-03.md)
