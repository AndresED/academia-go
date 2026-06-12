# Día 64 — Service discovery

**Módulo:** 05 Microservicios | **Semana:** 13 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Registrar y descubrir servicios con DNS, Consul o K8s DNS
- Implementar client-side load balancing en gRPC
- Gestionar health checks y circuit breaking
- Comparar con NestJS en K8s y service mesh

---

## Teoría

**Service discovery** resuelve dónde vive un servicio: DNS K8s (`orders.default.svc.cluster.local`), Consul, etcd o service mesh. Cliente gRPC necesita resolver targets dinámicos — no hardcodear IPs.

En Kubernetes: headless service + DNS devuelve múltiples A records; gRPC `dns:///` resolver o `kubernetes` resolver. **Client-side LB**: gRPC round_robin en service config JSON sobre múltiples backends.

Health: solo registrar instancias healthy; Consul health check HTTP/gRPC. **Circuit breaker** deja de enviar a instancia fallida — `gobreaker` wrapper.

NestJS en K8s: Service ClusterIP + múltiples pods; load balance en kube-proxy (L4). gRPC beneficia client-side LB porque L4 no entiende HTTP/2 multiplex.

Service mesh (Istio/Linkerd): mTLS, retries, traffic split — discovery via sidecar transparente. Go app sin mesh usa resolver + interceptors.

Local dev: docker-compose service names como DNS; `/etc/hosts` o env `ORDERS_SERVICE=localhost:50051`.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

---

## Comparación con TypeScript

NestJS microservice clients con K8s DNS ≈ grpc.Dial(`dns:///orders:50051`). Eureka/Consul ↔ registro explícito. Istio VirtualService ≈ traffic management mesh.

---

## Ejemplos

### Ejemplo 1: gRPC dns LB

```go
conn, err := grpc.NewClient(
    "dns:///order-service:50051",
    grpc.WithDefaultServiceConfig(`{"loadBalancingConfig":[{"round_robin":{}}]}`),
    grpc.WithTransportCredentials(insecure.NewCredentials()),
)
```

### Ejemplo 2: Consul register

```go
client, _ := api.NewClient(api.DefaultConfig())
agent := client.Agent()
agent.ServiceRegister(&api.AgentServiceRegistration{
    Name: "payment", Port: 50051,
    Check: &api.AgentServiceCheck{GRPC: "localhost:50051", Interval: "10s"},
})
```

### Ejemplo 3: Health aware

```go
func pickHealthy(instances []Instance) (Instance, error) {
    for _, i := range instances {
        if i.Healthy { return i, nil }
    }
    return Instance{}, errors.New("no healthy instances")
}
```


---

## Buenas prácticas

1. No hardcodear IPs en prod
2. gRPC round_robin en K8s
3. Health checks antes de register
4. Circuit breaker en client
5. DNS service names en compose

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Single IP dial | Sin failover | dns:/// + LB |
| Ignore unhealthy | Requests a pod dead | Readiness probe |
| L4 LB gRPC | Suboptimal | Client-side round_robin |
| Sin timeout discovery | Hang | Context deadline |

---

## Ejercicio guiado

1. Dos instancias mock order gRPC en puertos distintos.
2. Cliente dns:///localhost con round_robin.
3. Apaga una instancia — cliente sigue funcionando.
4. Documenta K8s Service YAML equivalente.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Registra servicio en Consul docker y descubre con gRPC resolver consul.

---

## Recursos

- https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- https://github.com/grpc/grpc/blob/master/doc/load-balancing.md
- https://www.consul.io/docs/discovery

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Client-side LB probado
- [ ] Health-aware selection

**Siguiente:** [Día 65 — Lab Saga Pedidos](../dia-05/dia-05.md)
