# Día 16 — I/O archivos

**Módulo:** 01 Fundamentos | **Semana:** 4 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Leer y escribir archivos con os y io packages
- Usar bufio para streaming y archivos grandes
- Manejar permisos, paths y errores de filesystem
- Aplicar defer Close y patterns de cleanup

---

## Teoría

**os.ReadFile/WriteFile** simplifican archivos pequeños — cargan todo en memoria. Para logs grandes o CSV streaming usa **bufio.Scanner/Reader** línea a línea — memoria acotada. Backend parsers de uploads y ETL usan streaming obligatoriamente.

**os.Open** retorna `*os.File` implementando io.Reader/Writer — combina con `io.Copy`, `json.NewDecoder` streaming. Siempre `defer f.Close()` — considera `defer func(){ _ = f.Close() }()` y check error en Close en código production (flush disks).

Paths: `filepath.Join` para cross-platform — no concat strings manual. **os.Stat**, `IsNotExist`, permisos `0o644`/`0o600`. Walk con `filepath.WalkDir` para árboles — cuidado symlinks en untrusted input.

Temp files: `os.CreateTemp`, cleanup en defer. Atomic writes: escribir temp + `os.Rename` — evita configs corruptas a medias. Patrón config reload en servicios.

Embeds Go 1.16+: `//go:embed` embebe assets en binario — templates, migraciones SQL — sin depender de filesystem en container. Alternativa a NestJS assets en dist/.

Errores: wrap con path en mensaje; no loguees paths con PII. Rate limit file watchers en dev — fsnotify en semanas avanzadas.

En contenedores, monta volúmenes read-only para configs y read-write solo donde persistes datos. Combina `io.LimitReader` al leer uploads no confiables para evitar DoS por archivos gigantes. NestJS Multer guarda en disco temporal — en Go valida tamaño antes de `ReadAll`.

Para observabilidad, loguea bytes procesados y duración por operación I/O sin incluir contenido sensible. En Windows desarrollo y Linux producción, `filepath` abstrae diferencias; evita hardcodear separadores.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Node fs/promises readFile ≈ os.ReadFile. Streams → io.Reader idiomatic en Go. path.join → filepath.Join. NestJS ConfigModule file → embed o viper.

---

## Ejemplos

### Ejemplo 1: ReadFile WriteFile

```go
func copyFile(src, dst string) error {
    data, err := os.ReadFile(src)
    if err != nil {
        return err
    }
    return os.WriteFile(dst, data, 0o644)
}
```

### Ejemplo 2: Scanner líneas

```go
func countLines(path string) (int, error) {
    f, err := os.Open(path)
    if err != nil {
        return 0, err
    }
    defer f.Close()
    sc := bufio.NewScanner(f)
    n := 0
    for sc.Scan() {
        n++
    }
    return n, sc.Err()
}
```

### Ejemplo 3: Atomic write

```go
func writeAtomic(path string, data []byte) error {
    tmp, err := os.CreateTemp(filepath.Dir(path), "tmp-*")
    if err != nil {
        return err
    }
    defer os.Remove(tmp.Name())
    if _, err := tmp.Write(data); err != nil {
        return err
    }
    return os.Rename(tmp.Name(), path)
}
```


---

## Buenas prácticas

1. Streaming para archivos grandes
2. filepath.Join para paths
3. Atomic write para configs críticas
4. Check error en Close cuando aplica
5. Valida paths contra directory traversal

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Olvidar Close | FD leak | defer Close + check err |
| ReadFile en GB files | OOM | Usa bufio streaming |
| Permisos 0777 | Inseguro | Usa 0644/0600 |
| Concat path manual | Windows bugs | filepath.Join |

---

## Ejercicio guiado

1. CLI `wc-go` cuenta líneas/palabras de archivos args.
2. Soporta stdin si no args.
3. Maneja errores por archivo sin abortar batch.
4. Test con temp files en testdata/.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa tail -f simplificado con polling o fsnotify preview.

---

## Recursos

- https://pkg.go.dev/os
- https://pkg.go.dev/bufio
- https://go.dev/doc/tutorial/working-with-templates

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Streaming vs ReadFile
- [ ] Atomic writes

**Siguiente:** [Día 17 — JSON](../dia-02/dia-02.md)
