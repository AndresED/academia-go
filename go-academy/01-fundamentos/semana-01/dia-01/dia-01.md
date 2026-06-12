# Día 01 — Instalación, entorno y primer programa Go

**Módulo:** 01 Fundamentos | **Semana:** 1 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Instalar Go y verificar tu entorno de desarrollo
- Entender la filosofía de Go y por qué es diferente a Node.js/TypeScript
- Crear tu primer módulo con `go mod init`
- Escribir, compilar y ejecutar un programa Go
- Comprender la estructura mínima de un proyecto Go

---

## Teoría

### ¿Qué es Go y por qué aprenderlo?

Go (Golang) es un lenguaje compilado creado en Google (2009) por Robert Griesemer, Rob Pike y Ken Thompson. Fue diseñado para resolver problemas concretos de ingeniería de software a escala:

1. **Compilación rápida** — A diferencia de C++, compila en segundos
2. **Runtime ligero** — Un binario estático sin JVM ni Node runtime
3. **Concurrencia nativa** — Goroutines y channels como primitivas del lenguaje
4. **Simplicidad deliberada** — ~25 keywords, sin herencia, sin generics complejos (hasta Go 1.18)
5. **Garbage Collector eficiente** — Memoria gestionada sin el overhead de V8 para backend

**¿Por qué Go para backend si ya dominas NestJS?**

| Aspecto | NestJS/Node | Go |
|---------|-------------|-----|
| Modelo de ejecución | Single-threaded + event loop | Multi-core nativo |
| Concurrencia | async/await, Promises | goroutines (KB de stack) |
| Deploy | node_modules + runtime | Binario único estático |
| Tipado | Gradual (TS) | Estático fuerte en compile-time |
| Performance | ~10-50k req/s típico | ~50-200k req/s típico |
| Ecosistema cloud | Maduro | Estándar de facto (K8s, Docker, Terraform) |

Go no reemplaza TypeScript en frontend ni en equipos que necesitan iteración ultra-rápida con ecosistema npm. Go brilla en **servicios de infraestructura, APIs de alto throughput, workers, y microservicios**.

### Instalación

#### Windows

```powershell
# Opción 1: Instalador oficial
# Descargar desde https://go.dev/dl/

# Opción 2: Con winget
winget install GoLang.Go

# Verificar
go version
# go version go1.22.x windows/amd64
```

#### Variables de entorno importantes

| Variable | Propósito | Valor típico |
|----------|-----------|--------------|
| `GOROOT` | Instalación de Go | Auto-detectado |
| `GOPATH` | Workspace legacy (Go modules lo hacen opcional) | `%USERPROFILE%\go` |
| `GOPROXY` | Proxy de módulos | `https://proxy.golang.org,direct` |
| `GO111MODULE` | Habilitar modules | `on` (default desde Go 1.16) |

**No necesitas configurar GOPATH manualmente** con Go modules modernos. Tu código vive donde quieras.

### Estructura de un programa Go

Todo programa Go es una composición de **paquetes**. El paquete `main` con función `main()` es el punto de entrada ejecutable.

```go
package main  // Declara que este archivo pertenece al paquete "main"

import "fmt"  // Importa el paquete de formato (como console.log de stdlib)

func main() {  // Punto de entrada — equivalente a index.ts o main.ts en Nest
    fmt.Println("Hola, Go Academy")
}
```

**Anatomía:**

- `package main` — Solo el paquete `main` produce ejecutables
- `import` — Importación de paquetes (solo los que uses, el compilador los elimina)
- `func main()` — Sin parámetros, sin return value
- `fmt.Println` — Función exportada (mayúscula inicial = pública)

### Go Modules — el equivalente a package.json

```bash
mkdir mi-primer-go
cd mi-primer-go
go mod init github.com/tu-usuario/mi-primer-go
```

Genera `go.mod`:

```go
module github.com/tu-usuario/mi-primer-go

go 1.22
```

| package.json | go.mod |
|--------------|--------|
| `"name"` | `module path` |
| `"dependencies"` | `require (...)` block |
| `"devDependencies"` | `require (...)` en go.mod o tools.go |
| `npm install` | `go mod tidy` |
| `node_modules/` | Cache en `$GOPATH/pkg/mod` |
| `package-lock.json` | `go.sum` |

### Compilar y ejecutar

```bash
# Ejecutar directamente (compila en temp y ejecuta)
go run .

# Compilar binario
go build -o app.exe .

# Ejecutar binario
./app.exe
```

**Diferencia clave con Node:** `go run` compila; no interpreta. Go es **siempre compilado**.

### Herramientas del toolchain

```bash
go fmt ./...      # Formatea código (como Prettier, pero obligatorio culturalmente)
go vet ./...      # Análisis estático básico
go test ./...     # Ejecuta tests
go mod tidy       # Limpia dependencias (como npm prune + install)
```

### Configurar VS Code / Cursor

Extensiones recomendadas:

- **Go** (Google) — gopls, linting, debugging
- **Error Lens** — Errores inline

Al abrir un `.go`, gopls se instalará automáticamente. Verifica:

```bash
go env GOPATH
# Debe mostrar ruta válida
```

Archivo `.vscode/settings.json` recomendado:

```json
{
  "go.useLanguageServer": true,
  "go.lintTool": "staticcheck",
  "editor.formatOnSave": true,
  "[go]": {
    "editor.defaultFormatter": "golang.go"
  }
}
```

---

## Comparación con TypeScript

| Concepto TS | Go | Nota |
|-------------|-----|------|
| `npx ts-node src/index.ts` | `go run .` | Go compila siempre |
| `npm init -y` | `go mod init module/path` | Module path suele ser URL git |
| `export default function` | `func Name()` con mayúscula | Export = capitalización |
| `import { x } from 'y'` | `import "path"` o `import alias "path"` | Sin destructuring |
| `console.log()` | `fmt.Println()` / `log.Println()` | |
| `tsconfig.json` | No existe equivalente | Go tiene convenciones fijas |
| `@types/node` | No necesario | Stdlib tipada nativamente |

**Filosofía de simplicidad:** Go rechaza deliberadamente features como excepciones, herencia, operador overloading, y annotations. Esto reduce la carga cognitiva y hace el código más uniforme entre equipos.

---

## Ejemplos

### Ejemplo 1: Hola Mundo con variables

```go
package main

import "fmt"

func main() {
    nombre := "Andrés"
    lenguaje := "Go"
    
    fmt.Printf("Hola %s, bienvenido a %s Academy\n", nombre, lenguaje)
}
```

### Ejemplo 2: Múltiples archivos en un paquete

`main.go`:
```go
package main

import "fmt"

func main() {
    mensaje := saludar("Academy")
    fmt.Println(mensaje)
}
```

`saludo.go`:
```go
package main

func saludar(destino string) string {
    return "Bienvenido a Go " + destino
}
```

**Regla:** Todos los archivos de un directorio comparten el mismo `package`.

### Ejemplo 3: Usando flag para argumentos CLI básicos

```go
package main

import (
    "flag"
    "fmt"
)

func main() {
    nombre := flag.String("name", "Mundo", "Nombre a saludar")
    flag.Parse()
    
    fmt.Printf("Hola, %s!\n", *nombre)
}
```

```bash
go run . -name Andrés
# Hola, Andrés!
```

---

## Buenas prácticas

1. **Siempre usa `go fmt`** — El formateo no es opcional en Go; es convención universal
2. **Module path = URL del repo** — Facilita `go get` y convenciones del ecosistema
3. **Un `main.go` delgado** — La lógica va en paquetes importables
4. **No ignores warnings de `go vet`** — Son bugs potenciales
5. **Versiona `go.sum`** — Es tu lockfile, commitealo siempre

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| `cannot find package` | Module path incorrecto o sin `go mod tidy` | Verificar imports y ejecutar `go mod tidy` |
| `main redeclared` | Dos funciones `main()` en package main | Solo una `main()` por ejecutable |
| `imported and not used` | Import sin uso | Eliminar import (gopls lo hace auto) |
| `declared but not used` | Variable sin uso | Compilador Go es estricto — usa `_` o elimina |
| GOPATH confusion | Tutoriales antiguos | Usa Go modules, ignora GOPATH para código |

---

## Ejercicio guiado

**Objetivo:** Crear proyecto `go-academy-day01` con saludo personalizado.

1. Crea carpeta y módulo:
   ```bash
   mkdir go-academy-day01 && cd go-academy-day01
   go mod init github.com/TU-USUARIO/go-academy-day01
   ```

2. Crea `main.go` que imprima:
   ```
   === Go Academy — Día 01 ===
   Estudiante: [tu nombre]
   Módulo: 01-fundamentos
   Go version: [detectada con runtime]
   ```

3. Crea `version.go` con función `goVersion()` que retorne la versión usando `runtime.Version()`

4. Ejecuta:
   ```bash
   go run .
   go build -o academy.exe .
   ```

5. Formatea y verifica:
   ```bash
   go fmt ./...
   go vet ./...
   ```

**Criterio de éxito:** Binario compila sin errores ni warnings.

---

## Laboratorio

### L01-A — Validador de entorno Go

**Contexto empresarial:** Eres el nuevo backend engineer en una startup que migra de Node.js a Go. El equipo DevOps necesita un script que valide que las máquinas de CI tienen Go correctamente configurado antes de ejecutar pipelines.

**Problema:** Crear CLI `goenv-check` que valide el entorno de desarrollo.

**Requerimientos funcionales:**
- Imprimir versión de Go instalada
- Imprimir GOOS y GOARCH
- Imprimir GOPATH y GOROOT
- Indicar si gopls está disponible (intentar ejecutar `go version` de gopls path)
- Resumen final: ✅ OK o ❌ FAIL

**Requerimientos técnicos:**
- Package `main` con al menos 2 archivos
- Usar `runtime` y `go env` via `os/exec`
- Output formateado con separadores visuales
- Exit code 0 si Go >= 1.21, exit code 1 si no

**Criterios de aceptación:**
- [ ] Compila con `go build`
- [ ] Muestra toda la información requerida
- [ ] Exit code correcto según versión
- [ ] Código formateado con `go fmt`
- [ ] README.md con instrucciones de uso

**Restricciones:**
- Sin dependencias externas (solo stdlib)
- Sin hardcodear paths de Windows/Linux — debe funcionar cross-platform

---

## Reto adicional

Investiga y responde por escrito (en tu repo como `NOTES.md`):

1. ¿Qué es gopls y por qué es diferente a tsserver?
2. ¿Por qué Go usa capitalización para export en lugar de `export` keyword?
3. Compara el tamaño de un "Hola Mundo" compilado en Go vs un bundle mínimo Node

---

## Recursos

- [Tour of Go](https://go.dev/tour/) — Interactivo, esencial
- [Effective Go](https://go.dev/doc/effective_go) — Guía de estilo oficial
- [Go Modules Reference](https://go.dev/ref/mod)
- [Installing Go on Windows](https://go.dev/doc/install)

---

## Checklist

- [ ] Go instalado y `go version` funciona
- [ ] Editor configurado con extensión Go
- [ ] Entiendo diferencia entre `go run` y `go build`
- [ ] Creé mi primer módulo con `go mod init`
- [ ] Completé ejercicio guiado
- [ ] Completé laboratorio L01-A (o al menos 90 min)
- [ ] Actualicé progress-tracker.md

**Siguiente:** [Día 02 — Variables, tipos y constantes](../dia-02/dia-02.md)
