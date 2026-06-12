# Día 34 — JWT

**Módulo:** 02 Backend | **Semana:** 7 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar autenticación JWT access/refresh en APIs Go
- Firmar y validar tokens con golang-jwt y claims tipados
- Proteger rutas Gin con middleware auth
- Equivaler Passport/JWT strategy y guards NestJS

---

## Teoría

**JWT** (JSON Web Token) transporta claims firmados: `sub` user ID, `exp` expiry, `iat` issued, roles custom. **Access token** corto (15m), **refresh token** largo (7d) rotatable en DB/redis. Stateless validation — API no consulta session store cada request si confía en firma — trade-off revocation.

**golang-jwt/jwt/v5**: `jwt.NewWithClaims(jwt.SigningMethodHS256, claims)` + `SignedString([]byte(secret))`. Parse: `jwt.ParseWithClaims` con callback validando alg y secret — nunca `alg:none`. RS256 con clave pública/privada para multi-service — JWKS endpoint.

**Claims struct**: embed `jwt.RegisteredClaims`, añade `Roles []string`. Valida exp/nbf automático si RegisteredClaims usado. Secret en env `JWT_SECRET` — rotación requiere dual-key window. No pongas PII sensible en payload — es base64 no encrypted.

**Middleware Gin auth**: lee `Authorization: Bearer <token>`, parse, setea user ID en context. `@UseGuards(JwtAuthGuard)` ≈ `r.Use(AuthMiddleware(secret))`. Roles: `RequireRole("admin")` middleware adicional checa claims.

Refresh flow: POST `/auth/refresh` con refresh token httpOnly cookie o body — emite nuevo access, rota refresh (detect reuse = revoke all). Hash refresh tokens en DB — no store plaintext.

Security: HTTPS only, short access TTL, validate issuer/audience si multi-tenant. Rate limit login. bcrypt/argon2 password hash en register — nunca JWT para passwords.

JWT access corto (15m) + refresh rotativo en httpOnly cookie o endpoint dedicado. Valida `iss`, `aud`, `exp`, algoritmo esperado — rechaza `none`. NestJS `@nestjs/jwt` ↔ golang-jwt/jwt/v5.

Claims mínimos en token; permisos pesados en DB o cache. Rotación de signing keys con kid header y JWKS endpoint.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest @nestjs/jwt JwtService.sign ≈ jwt.NewWithClaims. AuthGuard('jwt') ≈ AuthMiddleware. @Payload() decorator ≈ claims from context. PassportStrategy validate ≈ ParseWithClaims callback. refresh token rotation igual pattern manual.

---

## Ejemplos

### Ejemplo 1: Sign access token

```go
type Claims struct {
    UserID string `json:"uid"`
    jwt.RegisteredClaims
}

func SignAccess(secret []byte, userID string, ttl time.Duration) (string, error) {
    claims := Claims{
        UserID: userID,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(ttl)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
        },
    }
    return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(secret)
}
```

### Ejemplo 2: Auth middleware Gin

```go
func AuthMiddleware(secret []byte) gin.HandlerFunc {
    return func(c *gin.Context) {
        hdr := c.GetHeader("Authorization")
        tokenStr, ok := strings.CutPrefix(hdr, "Bearer ")
        if !ok {
            c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "missing token"})
            return
        }
        claims := &Claims{}
        _, err := jwt.ParseWithClaims(tokenStr, claims, func(t *jwt.Token) (any, error) {
            return secret, nil
        })
        if err != nil {
            c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "invalid token"})
            return
        }
        c.Set("userID", claims.UserID)
        c.Next()
    }
}
```

### Ejemplo 3: Password hash

```go
hash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
// store string(hash); compare with bcrypt.CompareHashAndPassword
```


---

## Buenas prácticas

1. Secret JWT en env, rotación planificada
2. Access corto + refresh rotatable
3. Claims mínimos sin PII
4. bcrypt/argon2 para passwords
5. HTTPS obligatorio producción

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Secret hardcoded | Compromiso total | Env var |
| Alg none aceptado | Forgery | Validate alg en callback |
| JWT como session larga | Revoke imposible | TTL corto access |
| Password en claims | Leak | Solo user id/roles |

---

## Ejercicio guiado

1. POST /auth/register + /auth/login retorna access JWT.
2. AuthMiddleware protege GET /me.
3. bcrypt hash passwords.
4. Tests login ok, token invalid 401, /me con token 200.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa refresh token rotation con tabla refresh_tokens hashed.

---

## Recursos

- https://github.com/golang-jwt/jwt
- https://jwt.io/introduction
- https://pkg.go.dev/golang.org/x/crypto/bcrypt

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Middleware auth Gin
- [ ] bcrypt passwords

**Siguiente:** [Día 35 — Lab API REST Usuarios + JWT](../dia-05/dia-05.md)
