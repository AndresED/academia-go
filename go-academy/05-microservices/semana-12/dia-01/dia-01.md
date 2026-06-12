# Día 56 — Protobuf

**Módulo:** 05 Microservicios | **Semana:** 12 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir mensajes y servicios en archivos .proto con sintaxis proto3
- Generar código Go con protoc y plugins oficiales
- Aplicar versionado de paquetes y compatibilidad hacia atrás
- Comparar Protobuf con DTOs TypeScript y class-validator en NestJS

---

## Teoría

**Protocol Buffers** es el lenguaje de contrato para gRPC: defines mensajes (`message Order`) y servicios (`service OrderService { rpc Get(...) }`) en `.proto`. El compilador `protoc` con plugin `protoc-gen-go` y `protoc-gen-go-grpc` genera structs Go y stubs cliente/servidor type-safe. A diferencia de JSON REST, el wire format es binario, compacto y con schema evolutivo via field numbers.

Proto3 elimina `required` — todos los campos son opcionales con presencia explícita en proto3 optional o wrappers (`google.protobuf.StringValue`). Campos `repeated` son slices; `map<K,V>` genera map Go. **Field numbers** son permanentes — nunca reutilices un número; añade campos nuevos con números nuevos para backward compatibility.

Organización: `api/order/v1/order.proto` con `package order.v1;` y `option go_package = "myapp/api/order/v1;orderv1"`. Versiona por directorio (`v1`, `v2`). Breaking changes (renombrar campo sin reservar, cambiar tipo) requieren nuevo package version. `reserved` bloquea números/nombres obsoletos.

NestJS microservices con `@GrpcMethod()` usan decorators; en Go el contrato vive en `.proto` compartido entre equipos — fuente única de verdad. Buf o `protoc` en CI valida lint (`buf lint`) y breaking detection (`buf breaking`).

JSON interop: `protojson` marshal/unmarshal para gateways REST↔gRPC. `oneof` modela uniones; `Any` para payloads dinámicos — úsalos con moderación. Documenta enums con prefijo consistente (`ORDER_STATUS_PENDING`).

Tooling: `make proto` target; commitea generated code o genera en CI según política del equipo. Nunca edites archivos `*.pb.go` a mano — se sobrescriben.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

---

## Comparación con TypeScript

NestJS `@GrpcMethod('GetOrder')` + TS interfaces generadas ≈ service impl en Go. class-validator DTOs ↔ proto messages sin validación runtime unless protovalidate. OpenAPI REST ↔ proto via grpc-gateway o connect.

---

## Ejemplos

### Ejemplo 1: order.proto

```go
syntax = "proto3";
package order.v1;
option go_package = "example.com/api/order/v1;orderv1";

message GetOrderRequest { string id = 1; }
message Order {
  string id = 1;
  string status = 2;
  int64 total_cents = 3;
}
service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
}
```

### Ejemplo 2: Generar

```go
# Makefile
proto:
	protoc --go_out=. --go-grpc_out=. api/order/v1/order.proto
```

### Ejemplo 3: Uso generated

```go
client := orderv1.NewOrderServiceClient(conn)
resp, err := client.GetOrder(ctx, &orderv1.GetOrderRequest{Id: "ord-1"})
if err != nil { return err }
fmt.Println(resp.Status)
```


---

## Buenas prácticas

1. Versiona protos por directorio v1/v2
2. Field numbers inmutables; usa reserved
3. buf lint en CI
4. go_package coherente con módulo
5. No editar pb.go manualmente

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Renumerar campos | Rompe compatibilidad wire | reserved + campo nuevo |
| string para enums | Sin type safety | enum tipado proto |
| Proto sin go_package | Import paths rotos | option go_package explícita |
| Breaking sin v2 | Clientes viejos fallan | Nuevo package order.v2 |

---

## Ejercicio guiado

1. Crea `api/payment/v1/payment.proto` con CreatePayment y Payment message.
2. Genera Go stubs.
3. Implementa servidor mock que retorna Payment fake.
4. Cliente main llama Get y loguea.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade `buf.yaml` con lint DEFAULT y breaking FILE; integra en GitHub Actions.

---

## Recursos

- https://protobuf.dev/programming-guides/proto3/
- https://grpc.io/docs/languages/go/quickstart/
- https://buf.build/docs/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Proto versionado correctamente
- [ ] Código generado compila

**Siguiente:** [Día 57 — gRPC server](../dia-02/dia-02.md)
