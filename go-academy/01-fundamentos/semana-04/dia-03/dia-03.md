# Día 18 — CLI flags

**Módulo:** 01 Fundamentos | **Semana:** 4 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Parsear flags con flag package stdlib
- Diseñar subcommands manuales o preparar Cobra
- Validar argumentos y mostrar help útil
- Integrar exit codes y stderr/stdout

---

## Teoría

Package **flag** define flags globales: `flag.String`, `flag.Int`, `flag.Parse()`. Args posicionales en `flag.Args()`. Simple CLIs internas — limitado para subcommands — Cobra (día 4) es estándar producción.

**flag.Var** custom types implementando flag.Value. **flag.Set** en tests. Help automático `-h` tras Parse. Usa `flag.ExitOnError` default — en librerías prefer `flag.NewFlagSet` con `ContinueOnError`.

Convenciones CLI: stdout data, stderr logs/errores; exit 0 success, 1 error uso, 2+ errores dominio. **context.Context** no aplica a CLI directamente — usa signal.Notify para SIGINT graceful shutdown.

Config precedence: flags > env > file > defaults — documenta orden. Similar a NestJS ConfigService layers.

Testing CLI: captura os.Stdout con pipe o ejecuta cmd package tests. Evita fmt.Println disperso — structured output JSON con `--output json`.

Preparación Cobra: flags persistentes vs locales, completion shells — migrar flag simple a cobra.Command tree.

Combina `flag` con variables de entorno para 12-factor: flags para dev local, env en K8s. Documenta defaults y rangos válidos en `--help`. NestJS `ConfigModule` centraliza esto — en CLI Go usa `spf13/viper` si la configuración crece más allá de unos pocos flags.

Valida flags mutuamente excluyentes en `main` antes de ejecutar subcomandos. Exit code 2 para usage error es convención POSIX que scripts CI pueden interpretar.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

NestJS CLI commander/yargs ≈ Cobra. process.argv parsing manual ≈ flag. --help, exit codes convención igual. env override → os.Getenv en Go.

---

## Ejemplos

### Ejemplo 1: Flags básicos

```go
func main() {
    name := flag.String("name", "world", "nombre")
    verbose := flag.Bool("v", false, "verbose")
    flag.Parse()
    if *verbose {
        log.Println("hola", *name)
    }
}
```

### Ejemplo 2: FlagSet aislado

```go
fs := flag.NewFlagSet("tool", flag.ContinueOnError)
port := fs.Int("port", 8080, "port")
_ = fs.Parse(os.Args[1:])
```

### Ejemplo 3: Custom Value

```go
type listFlags []string

func (l *listFlags) String() string { return strings.Join(*l, ",") }
func (l *listFlags) Set(v string) error {
    *l = append(*l, v)
    return nil
}
```


---

## Buenas prácticas

1. Documenta flags en help descriptivo
2. Exit codes consistentes
3. stderr para logs, stdout para data
4. Valida flags tras Parse
5. Prefiere Cobra para CLIs multi-command

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Parse antes de definir flags | Panic/order bug | Define all flags then Parse |
| Flag global en tests | Pollution | FlagSet aislado |
| No validar args | Silent wrong behavior | Validación explícita |
| Mezclar log y output | Pipes rotos | Separa streams |

---

## Ejercicio guiado

1. CLI `greeter` con --name, --times, --lang.
2. Valida times > 0.
3. Exit code 1 en error uso.
4. Test flag parsing con FlagSet.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

CLI que lee config YAML y permite override con flags documentando precedencia.

---

## Recursos

- https://pkg.go.dev/flag
- https://go.dev/doc/effective_go#command_line
- https://github.com/spf13/cobra

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Help y exit codes
- [ ] FlagSet en tests

**Siguiente:** [Día 19 — Cobra CLI](../dia-04/dia-04.md)
