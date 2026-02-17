# ?? Sistema de Autenticaci�n y Seguridad SAPFIAI

## ?? Tabla de Contenidos

1. [Arquitectura General](#-arquitectura-general)
2. [Diagrama de Entidad-Relaci�n](#-diagrama-de-entidad-relaci�n)
3. [Endpoints de Autenticaci�n](#-endpoints-de-autenticaci�n)
4. [Endpoints de Seguridad (Admin)](#-endpoints-de-seguridad-admin)
5. [Flujo Completo de Login](#-flujo-completo-de-login)
6. [Flujo de Refresh Token](#-flujo-de-refresh-token)
7. [Protecci�n Anti Fuerza Bruta](#-protecci�n-anti-fuerza-bruta)
8. [Entidades de Base de Datos](#-entidades-de-base-de-datos)
9. [Servicios Implementados](#-servicios-implementados)
10. [Configuraci�n](#-configuraci�n)
11. [Ejemplos de Uso con cURL](#-ejemplos-de-uso-con-curl)

---

## ??? Arquitectura General

El sistema sigue la arquitectura **Clean Architecture** con patr�n **CQRS** usando **MediatR**:

```mermaid
graph TB
    subgraph "Capa de Presentaci�n"
        A[Web API - Endpoints]
        B[Middleware IpBlocking]
    end
    
    subgraph "Capa de Aplicaci�n"
        C[Commands/Queries]
        D[Handlers]
        E[Interfaces]
    end
    
    subgraph "Capa de Dominio"
        F[Entidades]
        G[Enums]
    end
    
    subgraph "Capa de Infraestructura"
        H[Servicios]
        I[EF Core DbContext]
        J[Identity]
        K[Background Jobs]
    end
    
    subgraph "Base de Datos"
        L[(SQL Server)]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> H
    H --> I
    H --> J
    I --> L
    K --> H
    F --> I
    G --> F
```

---

## ?? Diagrama de Entidad-Relaci�n

```mermaid
erDiagram
    AspNetUsers ||--o{ RefreshTokens : "tiene"
    AspNetUsers ||--o{ AuditLogs : "genera"
    AspNetUsers ||--o{ LoginAttempts : "realiza"
    AspNetUsers }o--o{ AspNetRoles : "pertenece"
    AspNetRoles ||--o{ RolePermissions : "tiene"
    RolePermissions }o--|| Permissions : "referencia"
    
    AspNetUsers {
        string Id PK
        string UserName
        string Email
        string PasswordHash
        bool IsTwoFactorEnabled
        datetime LastLoginDate
        string LastLoginIp
        int FailedLoginAttempts
        datetime LastFailedLoginAttempt
        datetime LockoutEnd
        bool LockoutEnabled
    }
    
    RefreshTokens {
        int Id PK
        string Token UK
        string UserId FK
        datetime ExpiryDate
        datetime CreatedDate
        bool IsRevoked
        datetime RevokedDate
        string ReplacedByToken
        string CreatedByIp
        string RevokedByIp
        string ReasonRevoked
    }
    
    IpBlackLists {
        int Id PK
        string IpAddress
        string Reason
        datetime BlockedDate
        datetime ExpiryDate
        string BlockedBy
        string Notes
        int BlackListReason
    }
    
    LoginAttempts {
        int Id PK
        string Email
        string IpAddress
        datetime AttemptDate
        bool WasSuccessful
        string FailureReason
        int FailureReasonType
        string UserAgent
    }
    
    AuditLogs {
        int Id PK
        string UserId FK
        string Action
        datetime Timestamp
        string IpAddress
        string UserAgent
        string Details
        string Status
    }
    
    Permissions {
        int Id PK
        string Name
        string Description
        int Module
    }
    
    RolePermissions {
        int Id PK
        string RoleId FK
        int PermissionId FK
    }
    
    AspNetRoles {
        string Id PK
        string Name
    }
```

---

## ?? Endpoints de Autenticaci�n

### Base URL: `/api/Authentication`

| M�todo | Endpoint | Descripci�n | Auth Requerida |
|--------|----------|-------------|----------------|
| `POST` | `/register` | Registro de nuevo usuario | ? No |
| `POST` | `/login` | Inicio de sesi�n | ? No |
| `POST` | `/verify-2fa` | Verificar c�digo 2FA | ? No |
| `POST` | `/refresh-token` | Renovar access token | ? No |
| `POST` | `/logout` | Cerrar sesi�n (revoca refresh tokens) | ? S� |
| `POST` | `/revoke-token` | Revocar refresh token espec�fico | ? S� |
| `POST` | `/forgot-password` | Solicitar reset de contrase�a | ? No |
| `POST` | `/reset-password` | Restablecer contrase�a | ? No |
| `POST` | `/enable-2fa` | Habilitar autenticaci�n 2FA | ? S� |
| `GET` | `/audit-logs` | Obtener logs de auditor�a (admin) | ? Admin |
| `GET` | `/audit-logs/user/{userId}` | Logs de un usuario espec�fico | ? S� |

---

## ?? Endpoints de Seguridad (Admin)

### Base URL: `/api/Security`

| M�todo | Endpoint | Descripci�n | Auth Requerida |
|--------|----------|-------------|----------------|
| `GET` | `/blocked-ips` | Listar IPs bloqueadas | ? Admin |
| `POST` | `/block-ip` | Bloquear una IP manualmente | ? Admin |
| `POST` | `/unblock-ip` | Desbloquear una IP | ? Admin |
| `POST` | `/unlock-account` | Desbloquear cuenta de usuario | ? Admin |

---

## ?? Flujo Completo de Login

```mermaid
sequenceDiagram
    participant C as Cliente
    participant MW as IpBlockingMiddleware
    participant API as LoginHandler
    participant IPBL as IpBlackListService
    participant LA as LoginAttemptService
    participant AL as AccountLockService
    participant AUTH as AuthOperations
    participant 2FA as TwoFactorService
    participant JWT as JwtTokenGenerator
    participant RT as RefreshTokenService
    participant AUDIT as AuditLogService
    participant DB as Database

    C->>MW: POST /login {email, password, ipAddress}
    
    Note over MW,IPBL: 1. Verificar IP no bloqueada
    MW->>IPBL: IsIpBlockedAsync(ipAddress)
    IPBL->>DB: SELECT FROM IpBlackLists
    IPBL-->>MW: false
    MW->>API: Continuar
    
    Note over API,LA: 2. Rate Limiting por IP
    API->>LA: GetRecentAttemptsByIpAsync(ip, 15min)
    LA->>DB: COUNT LoginAttempts
    LA-->>API: 3 intentos
    
    Note over API,AUTH: 3. Verificar credenciales
    API->>AUTH: VerifyCredentialsAsync(email, password)
    AUTH->>DB: Verificar hash de contrase�a
    AUTH-->>API: {isValid: true, userId, email}
    
    Note over API,AL: 4. Verificar cuenta no bloqueada
    API->>AL: GetAccountLockStatusAsync(userId)
    AL->>DB: SELECT LockoutEnd FROM AspNetUsers
    AL-->>API: {isLocked: false}
    
    Note over API,2FA: 5. Verificar si tiene 2FA
    API->>2FA: IsTwoFactorEnabledAsync(userId)
    2FA->>DB: SELECT IsTwoFactorEnabled
    2FA-->>API: true
    
    Note over API,JWT: 6. Generar token temporal
    API->>JWT: GenerateToken(userId, requires2FA: true)
    JWT-->>API: tempToken
    
    Note over API,2FA: 7. Enviar c�digo 2FA
    API->>2FA: GenerateAndSendTwoFactorCodeAsync(userId)
    2FA->>DB: UPDATE TwoFactorCode
    2FA->>Email: SendTwoFactorCodeAsync(email, code)
    2FA-->>API: true
    
    Note over API,LA: 8. Registrar intento exitoso
    API->>LA: RecordAttemptAsync(email, ip, true)
    LA->>DB: INSERT INTO LoginAttempts
    
    Note over API,AUDIT: 9. Auditar acci�n
    API->>AUDIT: LogActionAsync("LOGIN_PENDING_2FA")
    AUDIT->>DB: INSERT INTO AuditLogs
    
    API-->>C: {success: true, token: tempToken, requires2FA: true}
    
    Note over C,API: Usuario ingresa c�digo 2FA
    C->>API: POST /verify-2fa {code, token}
    
    Note over API,2FA: 10. Validar c�digo 2FA
    API->>2FA: ValidateTwoFactorCodeAsync(userId, code)
    2FA->>DB: SELECT TwoFactorCode, Expiration
    2FA-->>API: true
    
    Note over API,JWT: 11. Generar token final
    API->>JWT: GenerateToken(userId, requires2FA: false)
    JWT-->>API: finalToken
    
    Note over API,RT: 12. Generar Refresh Token
    API->>RT: GenerateRefreshTokenAsync(userId, ip)
    RT->>DB: INSERT INTO RefreshTokens
    RT-->>API: refreshToken
    
    Note over API,AL: 13. Resetear contadores
    API->>AL: ResetFailedAttemptsAsync(userId)
    AL->>DB: UPDATE FailedLoginAttempts = 0
    
    Note over API,AUDIT: 14. Auditar login exitoso
    API->>AUDIT: LogActionAsync("LOGIN_SUCCESS")
    AUDIT->>DB: INSERT INTO AuditLogs
    
    API-->>C: {success: true, token: finalToken, refreshToken, user}
```

---

## ?? Flujo de Refresh Token

```mermaid
sequenceDiagram
    participant C as Cliente
    participant MW as IpBlockingMiddleware
    participant API as RefreshTokenHandler
    participant IPBL as IpBlackListService
    participant RT as RefreshTokenService
    participant JWT as JwtTokenGenerator
    participant DB as Database

    C->>MW: POST /refresh-token {refreshToken, ipAddress}
    
    Note over MW,IPBL: 1. Verificar IP
    MW->>IPBL: IsIpBlockedAsync(ipAddress)
    IPBL-->>MW: false
    MW->>API: Continuar
    
    Note over API,RT: 2. Validar Refresh Token
    API->>RT: ValidateRefreshTokenAsync(token, ip)
    RT->>DB: SELECT * FROM RefreshTokens WHERE Token = @token
    RT->>DB: Verificar: !IsRevoked AND ExpiryDate > NOW()
    RT-->>API: {isValid: true, userId, email}
    
    Note over API,JWT: 3. Generar nuevo Access Token
    API->>JWT: GenerateToken(userId, email, roles)
    JWT-->>API: newAccessToken
    
    Note over API,RT: 4. Rotar Refresh Token
    API->>RT: GenerateRefreshTokenAsync(userId, ip)
    RT->>DB: INSERT INTO RefreshTokens (nuevo)
    RT-->>API: newRefreshToken
    
    Note over API,RT: 5. Revocar token anterior
    API->>RT: RevokeRefreshTokenAsync(oldToken, ip)
    RT->>DB: UPDATE RefreshTokens SET IsRevoked = 1, ReplacedByToken = @newToken
    
    API-->>C: {token: newAccessToken, refreshToken: newRefreshToken}
```

---

## ??? Protecci�n Anti Fuerza Bruta

### M�ltiples Capas de Seguridad

```mermaid
graph TD
    A[Intento de Login] --> B{IP Bloqueada?}
    B -->|S�| C[HTTP 403 - Acceso Denegado]
    B -->|No| D{Rate Limit IP?}
    D -->|>5 intentos en 15min| E[Rechazar - Demasiados intentos]
    D -->|OK| F{Verificar Credenciales}
    F -->|Inv�lidas| G[Incrementar Contador]
    F -->|V�lidas| H{Cuenta Bloqueada?}
    G --> I{>10 intentos en 1h?}
    I -->|S�| J[Bloquear IP 24h]
    I -->|No| K{>5 intentos fallidos?}
    K -->|S�| L[Bloquear cuenta 15min]
    K -->|No| E
    H -->|S�| M[Rechazar - Cuenta bloqueada]
    H -->|No| N[Login Exitoso]
    N --> O[Resetear Contadores]
    O --> P[Generar Tokens]
```

### Configuraci�n de Seguridad

```json
{
  "Security": {
    "RefreshToken": {
      "ExpirationDays": 7,
      "MaxActiveTokensPerUser": 5
    },
    "RateLimiting": {
      "MaxAttemptsPerIp": 5,
      "WindowMinutes": 15,
      "IpBlockDurationMinutes": 60
    },
    "AccountLock": {
      "MaxFailedAttempts": 5,
      "LockoutMinutes": 15,
      "ResetFailedAttemptsAfterMinutes": 60
    },
    "BlackList": {
      "EnableAutoBlock": true,
      "AutoBlockAfterAttempts": 10,
      "AutoBlockDurationHours": 24
    }
  }
}
```

---

## ??? Entidades de Base de Datos

### RefreshToken

| Campo | Tipo | Descripci�n |
|-------|------|-------------|
| `Id` | int | PK, Identity |
| `Token` | string(500) | Token �nico (base64) |
| `UserId` | string(450) | FK a AspNetUsers |
| `ExpiryDate` | datetime | Fecha de expiraci�n |
| `CreatedDate` | datetime | Fecha de creaci�n |
| `IsRevoked` | bool | Si fue revocado |
| `RevokedDate` | datetime? | Cu�ndo fue revocado |
| `ReplacedByToken` | string(500)? | Token que lo reemplaz� |
| `CreatedByIp` | string(45)? | IP de creaci�n |
| `RevokedByIp` | string(45)? | IP de revocaci�n |
| `ReasonRevoked` | string(500)? | Raz�n de revocaci�n |

### IpBlackList

| Campo | Tipo | Descripci�n |
|-------|------|-------------|
| `Id` | int | PK, Identity |
| `IpAddress` | string(45) | Direcci�n IP |
| `Reason` | string(500) | Raz�n del bloqueo |
| `BlockedDate` | datetime | Cu�ndo se bloque� |
| `ExpiryDate` | datetime? | Cu�ndo expira (null = permanente) |
| `BlockedBy` | string(450)? | Qui�n bloque� |
| `Notes` | string(1000)? | Notas adicionales |
| `BlackListReason` | enum | ManualBlock, TooManyAttempts, SuspiciousActivity, ReportedAbuse |

### LoginAttempt

| Campo | Tipo | Descripci�n |
|-------|------|-------------|
| `Id` | int | PK, Identity |
| `Email` | string(256) | Email del intento |
| `IpAddress` | string(45) | IP del intento |
| `AttemptDate` | datetime | Cu�ndo ocurri� |
| `WasSuccessful` | bool | Si fue exitoso |
| `FailureReason` | string(500)? | Raz�n del fallo |
| `FailureReasonType` | enum? | InvalidCredentials, AccountLocked, IpBlocked, etc. |
| `UserAgent` | string(500)? | User agent del navegador |

### ApplicationUser (extends IdentityUser)

```csharp
public class ApplicationUser : IdentityUser
{
    public bool IsTwoFactorEnabled { get; set; }
    public DateTime? LastLoginDate { get; set; }
    public string? LastLoginIp { get; set; }
    public int FailedLoginAttempts { get; set; }
    public DateTime? LastFailedLoginAttempt { get; set; }
    
    // Relaciones
    public ICollection<AuditLog> AuditLogs { get; set; }
}
```

---

## ?? Servicios Implementados

### 1. IRefreshTokenService

```csharp
Task<RefreshToken> GenerateRefreshTokenAsync(string userId, string ipAddress);
Task<(bool isValid, string? userId, string? email)> ValidateRefreshTokenAsync(string token, string ipAddress);
Task<bool> RevokeRefreshTokenAsync(string token, string ipAddress, string reason);
Task<int> RevokeAllUserTokensAsync(string userId, string ipAddress, string reason);
Task<IEnumerable<RefreshToken>> GetActiveTokensByUserAsync(string userId);
Task<int> CleanupExpiredTokensAsync();
```

### 2. IIpBlackListService

```csharp
Task<bool> IsIpBlockedAsync(string ipAddress);
Task<IpBlackList> BlockIpAsync(string ipAddress, string reason, BlackListReason type, string? blockedBy, DateTime? expiryDate, string? notes);
Task<bool> UnblockIpAsync(string ipAddress, string unblockedBy);
Task<IEnumerable<IpBlackList>> GetBlockedIpsAsync(bool activeOnly = true);
Task<int> CleanupExpiredBlocksAsync();
Task<IpBlackList?> GetBlockInfoAsync(string ipAddress);
```

### 3. ILoginAttemptService

```csharp
Task RecordAttemptAsync(string email, string ipAddress, bool wasSuccessful, string? failureReason, LoginFailureReason? type, string? userAgent);
Task<int> GetRecentAttemptsByIpAsync(string ipAddress, int minutes = 15);
Task<int> GetFailedAttemptsByEmailAsync(string email, int minutes = 60);
Task<bool> ShouldBlockIpAsync(string ipAddress);
Task<bool> ShouldLockAccountAsync(string email);
Task<int> CleanupOldAttemptsAsync(int daysToKeep = 30);
```

### 4. IAccountLockService

```csharp
Task<bool> LockAccountAsync(string userId, int lockoutMinutes = 15);
Task<bool> UnlockAccountAsync(string userId);
Task<bool> IsAccountLockedAsync(string userId);
Task<int> IncrementFailedAttemptsAsync(string userId);
Task ResetFailedAttemptsAsync(string userId);
Task<(bool isLocked, DateTime? lockoutEnd, int failedAttempts)> GetAccountLockStatusAsync(string userId);
```

### 5. Background Job: SecurityCleanupJob

Ejecuta cada 1 hora:
- Limpia refresh tokens expirados
- Limpia bloqueos de IP expirados  
- Limpia intentos de login > 30 d�as

---

## ?? Configuraci�n

### appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=SAPFIAIDb;..."
  },
  "Jwt": {
    "Key": "TU_CLAVE_SECRETA_MUY_LARGA_Y_SEGURA",
    "Issuer": "SAPFIAI",
    "Audience": "SAPFIAI-Users",
    "ExpireMinutes": "15"
  },
  "Security": {
    "RefreshToken": {
      "ExpirationDays": 7,
      "MaxActiveTokensPerUser": 5
    },
    "RateLimiting": {
      "MaxAttemptsPerIp": 5,
      "WindowMinutes": 15
    },
    "AccountLock": {
      "MaxFailedAttempts": 5,
      "LockoutMinutes": 15
    },
    "BlackList": {
      "EnableAutoBlock": true,
      "AutoBlockAfterAttempts": 10,
      "AutoBlockDurationHours": 24
    }
  },
  "Brevo": {
    "ApiKey": "TU_API_KEY_DE_BREVO",
    "SenderEmail": "noreply@tudominio.com",
    "SenderName": "SAPFIAI"
  }
}
```

### Variables de Entorno (.env)

```bash
# Base de datos
ConnectionStrings__DefaultConnection="Server=...;Database=SAPFIAIDb;..."

# JWT
Jwt__Key="TU_CLAVE_SECRETA_MUY_LARGA_Y_SEGURA"
Jwt__Issuer="SAPFIAI"
Jwt__Audience="SAPFIAI-Users"
Jwt__ExpireMinutes="15"

# Brevo Email
Brevo__ApiKey="xkeysib-..."
Brevo__SenderEmail="noreply@tudominio.com"
Brevo__SenderName="SAPFIAI"

# Seguridad
Security__RefreshToken__ExpirationDays="7"
Security__RateLimiting__MaxAttemptsPerIp="5"
Security__AccountLock__MaxFailedAttempts="5"
```

---

## ?? Ejemplos de Uso con cURL

### 1. Registro de Usuario

```bash
curl -X POST https://localhost:5001/api/Authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "userName": "juan.perez",
    "email": "juan.perez@example.com",
    "password": "Pass123!@#",
    "confirmPassword": "Pass123!@#"
  }'
```

**Respuesta exitosa:**
```json
{
  "success": true,
  "userId": "abc123...",
  "message": "Usuario registrado exitosamente"
}
```

### 2. Login (con 2FA habilitado)

```bash
curl -X POST https://localhost:5001/api/Authentication/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "juan.perez@example.com",
    "password": "Pass123!@#"
  }'
```

**Respuesta (requiere 2FA):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "requires2FA": true,
  "message": "C�digo de verificaci�n enviado a tu correo"
}
```

### 3. Verificar C�digo 2FA

```bash
curl -X POST https://localhost:5001/api/Authentication/verify-2fa \
  -H "Content-Type: application/json" \
  -d '{
    "code": "123456",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }'
```

**Respuesta exitosa:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "xW3k9pLmN7vQ2rT8yU4jK5sF1hG6dA0zC...",
  "refreshTokenExpiry": "2024-02-24T10:30:00Z",
  "user": {
    "id": "abc123...",
    "userName": "juan.perez",
    "email": "juan.perez@example.com"
  }
}
```

### 4. Refresh Token

```bash
curl -X POST https://localhost:5001/api/Authentication/refresh-token \
  -H "Content-Type: application/json" \
  -d '{
    "refreshToken": "xW3k9pLmN7vQ2rT8yU4jK5sF1hG6dA0zC..."
  }'
```

**Respuesta:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "yN2m8qOlP6wR3sU9zV5kL4tG2iH7eB1aC...",
  "refreshTokenExpiry": "2024-02-24T10:30:00Z"
}
```

### 5. Logout

```bash
curl -X POST https://localhost:5001/api/Authentication/logout \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

**Respuesta:**
```json
{
  "succeeded": true
}
```

### 6. Bloquear IP (Admin)

```bash
curl -X POST https://localhost:5001/api/Security/block-ip \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d '{
    "ipAddress": "192.168.1.100",
    "reason": "Actividad sospechosa detectada",
    "blackListReason": 2,
    "expiryDate": "2024-02-20T23:59:59Z",
    "notes": "M�ltiples intentos de login fallidos"
  }'
```

### 7. Ver Logs de Auditor�a (Admin)

```bash
curl -X GET "https://localhost:5001/api/Authentication/audit-logs?pageNumber=1&pageSize=20&action=LOGIN_SUCCESS" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

---

## ?? Seguridad Implementada

### ? Caracter�sticas de Seguridad

1. **Refresh Token con Rotaci�n**
   - Tokens de 7 d�as de duraci�n
   - Rotaci�n autom�tica al renovar
   - M�ximo 5 tokens activos por usuario
   - Revocaci�n en cascada

2. **Rate Limiting por IP**
   - M�ximo 5 intentos en 15 minutos
   - Bloqueo temporal de 60 minutos
   - Tracking de todos los intentos

3. **Black List de IPs**
   - Bloqueo manual de IPs sospechosas
   - Bloqueo autom�tico tras 10 intentos fallidos
   - Bloqueos temporales o permanentes

4. **Bloqueo de Cuentas**
   - Bloqueo tras 5 intentos fallidos
   - Lockout de 15 minutos
   - Reseteo autom�tico de contadores

5. **Auditor�a Completa**
   - Todos los eventos registrados
   - IP y User-Agent capturados
   - B�squeda por usuario, acci�n, fecha

6. **Background Jobs**
   - Limpieza autom�tica de tokens expirados
   - Limpieza de bloqueos expirados
   - Limpieza de logs antiguos

---

## ?? Notas T�cnicas

### Middleware Order

El orden de los middlewares es **cr�tico**:

```csharp
app.UseHealthChecks("/health");
app* 