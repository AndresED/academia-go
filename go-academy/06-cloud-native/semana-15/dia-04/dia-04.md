# Día 74 — AWS ECS/EKS

**Módulo:** 06 Cloud Native | **Semana:** 15 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Contrastar despliegue Go en ECS Fargate vs EKS
- Configurar task definitions, services y ALB
- Entender IAM roles y networking VPC
- Comparar con NestJS en AWS Elastic Beanstalk/ECS

---

## Teoría

**ECS Fargate**: task definition (imagen ECR, CPU/mem, env), service mantiene tasks, ALB target group health checks. Sin gestionar nodes — simpler que EKS para equipos pequeños. Go binario pequeño = tasks baratas.

**EKS**: control plane managed, tú gestionas node groups o Fargate profiles. Más flexibilidad (CRDs, operators, mesh). Coste operativo mayor — elige si necesitas ecosistema K8s.

ECR: push imagen `aws ecr get-login-password | docker login` — tags sha inmutables. Lifecycle policy limpia imágenes viejas.

IAM: task role ECS permite S3/Dynamo sin keys en container. EKS IRSA equivalente. Least privilege — no AdministratorAccess en task.

Networking: tasks en subnets privadas, ALB público, security groups mínimos (ALB→task port only).

NestJS en AWS: Elastic Beanstalk legacy; ECS/EKS es estándar actual. Copilot CLI simplifica ECS deploy.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS ECS ≈ mismo task definition con más RAM. Beanstalk ≈ evitar greenfield. Serverless Framework Lambda Go ↔ Fargate long-running — API REST usa containers.

---

## Ejemplos

### Ejemplo 1: ECS task

```go
{
  "family": "api",
  "containerDefinitions": [{
    "name": "api",
    "image": "123.dkr.ecr.us-east-1.amazonaws.com/api:sha",
    "memory": 256,
    "essential": true,
    "portMappings": [{ "containerPort": 8080 }],
    "healthCheck": {
      "command": ["CMD-SHELL", "wget -qO- http://localhost:8080/healthz || exit 1"]
    }
  }]
}
```

### Ejemplo 2: ECR push

```go
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin $ECR
docker tag api:local $ECR/api:$GIT_SHA
docker push $ECR/api:$GIT_SHA
```

### Ejemplo 3: ALB target

```go
healthCheckPath: /readyz
healthCheckIntervalSeconds: 30
matcher: "200"
```


---

## Buenas prácticas

1. Tasks en subnets privadas
2. ECR tags inmutables
3. IAM task role least privilege
4. ALB health /readyz
5. EKS solo si necesitas K8s

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Admin IAM task | Blast radius | Rol específico S3 bucket |
| Public task IP | Ataque directo | Private + ALB |
| Latest ECR tag prod | Ambigüedad | Git sha tag |
| SG 0.0.0.0/0 task | Abierto | SG ALB only |

---

## Ejercicio guiado

1. Push imagen lab a ECR (o LocalStack sim).
2. Task definition JSON.
3. Documenta ECS vs EKS decisión.
4. Diagrama VPC simplificado.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Terraform módulo ECR+ECS service para api Go.

---

## Recursos

- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/
- https://docs.aws.amazon.com/eks/latest/userguide/
- https://aws.github.io/copilot-cli/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] ECR push documentado
- [ ] ECS vs EKS criterios

**Siguiente:** [Día 75 — CI/CD GitHub Actions](../dia-05/dia-05.md)
