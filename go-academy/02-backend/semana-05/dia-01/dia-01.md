# Día 21 — net/http

**Módulo:** 02 Backend | **Semana:** 5 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Comprender el paquete net/http del stdlib y su modelo cliente/servidor
- Crear servidor HTTP mínimo con http.ListenAndServe y handlers
- Realizar peticiones con http.Client y context para timeouts
- Comparar net/http con HttpModule/axios en NestJS y sus trade-offs

---

## Teoría

El paquete **net/http** es la base HTTP de Go: sin frameworks, expone `http.Server`, `http.Client`, `http.Handler` y tipos de request/response. Cada request entrante es manejada en su propia goroutine — concurrencia gratuita similar a que NestJS procese requests en paralelo, pero aquí el modelo es explícito en el runtime. Para microservicios pequeños o sidecars, net/http puro evita dependencias y reduce superficie de ataque.

**http.ListenAndServe(addr, handler)** bloquea el hilo principal escuchando TCP. Si `handler` es `nil`, usa `DefaultServeMux` — registro global que en producción conviene evitar (colisiones de rutas entre paquetes). Patrón idiomático: `http.NewServeMux()` dedicado o router de terceros (Gin, chi) montado como `Handler`.

El lado cliente: `http.Get`, `http.Post` son atajos; producción usa `&http.Client{Timeout: ...}` reutilizable con connection pooling interno. **context.Context** en `req.WithContext(ctx)` propaga cancelación y deadlines — equivalente a AbortController en fetch o interceptors con timeout en NestJS HttpService.

**http.Handler** es la interfaz central: `ServeHTTP(ResponseWriter, *Request)`. Funciones adaptan con `http.HandlerFunc`. Middleware en stdlib se compone encadenando handlers — semana 5 día 3 profundiza. ResponseWriter escribe status, headers y body; solo el primer `WriteHeader` fija código HTTP.

TLS: `ListenAndServeTLS` o `Server{TLSConfig}` para HTTPS. En Kubernetes/Ingress el TLS suele terminarse en el edge — el pod escucha HTTP interno. Health checks (`/healthz`, `/readyz`) son handlers triviales pero críticos para orquestadores.

Limitaciones stdlib: routing limitado (path exacto en ServeMux 1.22+ soporta métodos y wildcards), sin binding/validación DTO integrada, middleware manual. Muchos equipos usan net/http como transporte y chi/Gin como capa routing — entender stdlib primero evita magia opaca después.

Configura `http.Server` con `ReadHeaderTimeout`, `IdleTimeout` y `MaxHeaderBytes` — protección contra slowloris y headers enormes. NestJS usa Express/Fastify con timeouts similares vía middleware o configuración del adapter.

En producción detrás de reverse proxy, habilita `http.Server` con TLS terminado en nginx/ALB y confía en `X-Forwarded-For` solo si el proxy sanitiza entradas.

---

## Comparación con TypeScript

NestJS `@Controller()` + Express ≈ ServeMux + handlers; `HttpService` ≈ http.Client. No hay decoradores `@Get()` — registras rutas imperativamente. Middleware Nest ≈ funciones `func(next http.Handler) http.Handler`. Inyección DI no existe en stdlib — construyes structs manualmente.

---

## Ejemplos

### Ejemplo 1: Servidor mínimo

```go
func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        _, _ = w.Write([]byte("ok"))
    })
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

### Ejemplo 2: Cliente con timeout

```go
client := &http.Client{Timeout: 5 * time.Second}
req, _ := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()
body, _ := io.ReadAll(resp.Body)
```

### Ejemplo 3: Handler interface

```go
type greeter struct{}

func (g greeter) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "hello")
}

func main() {
    http.Handle("/hi", greeter{})
}
```


---

## Buenas prácticas

1. ServeMux dedicado por servicio, evita DefaultServeMux
2. http.Client reutilizable con Timeout configurado
3. Context en todas las peticiones salientes
4. Health/readiness endpoints desde día uno
5. Cierra resp.Body en cliente siempre

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| DefaultServeMux global | Colisiones rutas | NewServeMux propio |
| Sin Timeout en Client | Goroutines colgadas | Client.Timeout o context |
| Olvidar Close Body | Connection leak | defer resp.Body.Close() |
| WriteHeader después Write | Status 200 silencioso | WriteHeader primero |

---

## Ejercicio guiado

1. Servidor `:8080` con `/health` y `/api/v1/ping`.
2. Cliente CLI que llama ping con timeout 2s.
3. Propaga context cancel desde SIGINT.
4. Test handler con httptest.ResponseRecorder.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade graceful shutdown con Server.Shutdown(ctx) capturando SIGTERM.

---

## Recursos

- https://pkg.go.dev/net/http
- https://go.dev/doc/articles/wiki/
- https://go.dev/blog/context

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Handler vs HandlerFunc claro
- [ ] Client con timeout

**Siguiente:** [Día 22 — Handlers y routing](../dia-02/dia-02.md)
