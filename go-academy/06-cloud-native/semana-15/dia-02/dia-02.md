# Día 72 — Services/Ingress

**Módulo:** 06 Cloud Native | **Semana:** 15 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Exponer pods con ClusterIP, NodePort y LoadBalancer
- Configurar Ingress con TLS y path routing
- Entender DNS interno y external-dns
- Comparar con NestJS detrás de nginx ingress

---

## Teoría

**Service** K8s abstrae pods: selector `app: api` → endpoints dinámicos. **ClusterIP** (default) solo interno. **LoadBalancer** provisiona LB cloud (ALB/NLB). **NodePort** dev — evita en prod.

**Ingress** L7 HTTP routing: host `api.example.com`, paths `/v1/` → service api:8080. Controller nginx/traefik implementa. TLS: cert-manager + Let's Encrypt `Certificate` CRD.

gRPC en Ingress: annotations `backend-protocol: GRPC` en nginx. O usar ALB ingress gRPC nativo AWS.

NestJS típico: Ingress → Service → Deployment pods 3000. Go 8080 — mismo patrón. CORS en app o ingress según arquitectura.

Internal only microservices: ClusterIP sin Ingress — solo mesh interno. API gateway público único.

NetworkPolicy opcional restringe tráfico pod-to-pod — zero trust progresivo.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS reverse proxy nginx ≈ Ingress controller. @Controller global prefix ≈ Ingress path. AWS ALB Ingress Controller ≈ LoadBalancer + rules.

---

## Ejemplos

### Ejemplo 1: service.yaml

```go
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: { app: api }
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

### Ejemplo 2: ingress.yaml

```go
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  tls:
    - hosts: [api.example.com]
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: api, port: { number: 80 } }
```

### Ejemplo 3: grpc ingress

```go
metadata:
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "GRPC"
```


---

## Buenas prácticas

1. ClusterIP para internos
2. TLS en Ingress prod
3. pathType Prefix explícito
4. gRPC annotation si aplica
5. DNS interno service.namespace

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| NodePort prod | Expone puertos | LoadBalancer/Ingress |
| Ingress sin TLS | MITM | cert-manager |
| Selector mismatch | No endpoints | Labels match pods |
| CORS doble | Headers rotos | Una capa CORS |

---

## Ejercicio guiado

1. Service + Ingress local (minikube/kind).
2. curl via ingress host.
3. TLS self-signed o mkcert.
4. Documenta DNS setup.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Split ingress: /api REST y grpc host separado api-grpc.example.com.

---

## Recursos

- https://kubernetes.io/docs/concepts/services-networking/service/
- https://kubernetes.io/docs/concepts/services-networking/ingress/
- https://cert-manager.io/docs/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Service routable
- [ ] Ingress con TLS

**Siguiente:** [Día 73 — ConfigMaps/Secrets](../dia-03/dia-03.md)
