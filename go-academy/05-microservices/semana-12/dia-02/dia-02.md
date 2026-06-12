# Día 57 — gRPC server

**Módulo:** 05 Microservicios | **Semana:** 12 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar servicios gRPC registrando generated server interface
- Configurar grpc.Server con TLS, keepalive y reflection opcional
- Mapear errores de dominio a status codes gRPC
- Comparar con @GrpcMethod controllers en NestJS microservices

---

## Teoría

Un **servidor gRPC** implementa la interface generada `OrderServiceServer` embebiendo `UnimplementedOrderServiceServer` para forward compatibility. Registras con `orderv1.RegisterOrderServiceServer(grpcServer, &OrderServer{deps})`. Escucha en `grpc.NewServer()` + `net.Listen` o usa `grpc.NewServer(opts...)` con interceptors (día 4).

Cada RPC method recibe `context.Context` y request proto; retorna response proto + `error`. El error se traduce a `status.Error(codes.NotFound, "order not found")` — cliente recibe código gRPC estándar. Mapea errores dominio: `ErrNotFound`→`codes.NotFound`, `ErrInvalid`→`codes.InvalidArgument`, `ErrUnauthorized`→`codes.Unauthenticated`.

TLS en producción: `credentials.NewServerTLSFromFile(cert, key)` en `grpc.Creds`. Keepalive evita conexiones zombie en L4 LB. **Reflection** (`reflection.Register(s)`) habilita `grpcurl` en dev — deshabilita en prod expuesto.

NestJS `@GrpcMethod()` en controller + `package` del proto ≈ struct server con métodos. Nest transport gRPC usa mismo contrato; Go es más explícito en registro y lifecycle del `grpc.Server`.

Graceful stop: `s.GracefulStop()` en SIGTERM — deja de aceptar RPCs nuevos y drena en vuelo. Combina con health service (`grpc.health.v1`) para K8s readiness.

Testing: `bufconn` o `httptest`-style `grpc/test` server in-process; cliente conecta a listener en memoria sin red real.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

---

## Comparación con TypeScript

NestJS `app.connectMicroservice({ transport: Transport.GRPC })` ≈ `grpc.NewServer` + `Serve`. Exception filters ↔ `status.Errorf`. Guards/auth ↔ interceptors unary.

---

## Ejemplos

### Ejemplo 1: Server impl

```go
type OrderServer struct {
    orderv1.UnimplementedOrderServiceServer
    uc *GetOrderUseCase
}

func (s *OrderServer) GetOrder(ctx context.Context, req *orderv1.GetOrderRequest) (*orderv1.Order, error) {
    o, err := s.uc.Execute(ctx, req.Id)
    if errors.Is(err, domain.ErrNotFound) {
        return nil, status.Error(codes.NotFound, "order not found")
    }
    if err != nil { return nil, status.Error(codes.Internal, "internal") }
    return toProto(o), nil
}
```

### Ejemplo 2: Main serve

```go
lis, _ := net.Listen("tcp", ":50051")
s := grpc.NewServer()
orderv1.RegisterOrderServiceServer(s, &OrderServer{uc: uc})
reflection.Register(s)
go func() { <-sig; s.GracefulStop() }()
s.Serve(lis)
```

### Ejemplo 3: Error mapping

```go
func toGRPC(err error) error {
    switch {
    case errors.Is(err, domain.ErrNotFound):
        return status.Error(codes.NotFound, err.Error())
    case errors.Is(err, domain.ErrInvalid):
        return status.Error(codes.InvalidArgument, err.Error())
    default:
        return status.Error(codes.Internal, "internal error")
    }
}
```


---

## Buenas prácticas

1. Embebe Unimplemented*Server
2. Mapea errores a codes gRPC
3. GracefulStop en SIGTERM
4. TLS en prod
5. Health service para K8s

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Retornar err Go crudo | codes.Unknown | status.Error con code |
| Sin GracefulStop | RPCs cortados | Trap SIGTERM |
| Reflection en prod público | Superficie ataque | Solo dev/staging |
| Panic en handler | Crash proceso | Recovery interceptor |

---

## Ejercicio guiado

1. Implementa PaymentService con Create y Get.
2. Mapea 3 errores dominio a codes.
3. Test con bufconn client.
4. grpcurl list contra reflection local.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade servidor gRPC health checking y regístralo para probes K8s gRPC.

---

## Recursos

- https://grpc.io/docs/languages/go/
- https://pkg.go.dev/google.golang.org/grpc
- https://pkg.go.dev/google.golang.org/grpc/status

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Servidor compila y registra RPCs
- [ ] Errores mapeados a codes

**Siguiente:** [Día 58 — gRPC client](../dia-03/dia-03.md)
