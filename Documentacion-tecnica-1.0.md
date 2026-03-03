# Documentación Técnica SAPFIAI v1.0

---

## 📋 Tabla de Contenidos

1. [Visión General del Proyecto](#1-visión-general-del-proyecto)
2. [Arquitectura del Sistema](#2-arquitectura-del-sistema)
3. [Estructura de Capas Detallada](#3-estructura-de-capas-detallada)
4. [Sistema de Seguridad](#4-sistema-de-seguridad)
5. [Patrones de Arquitectura y Diseño](#5-patrones-de-arquitectura-y-diseño)
6. [Pipeline de Procesamiento](#6-pipeline-de-procesamiento)
7. [Gestión de Datos](#7-gestión-de-datos)
8. [Inyección de Dependencias](#8-inyección-de-dependencias)
9. [Manejo de Errores](#9-manejo-de-errores)
10. [Testing](#10-testing)
11. [Consideraciones de Producción](#11-consideraciones-de-producción)

---

## 1. Visión General del Proyecto

### 1.1 Descripción

SAPFIAI es una solución empresarial construida sobre **ASP.NET Core 8.0** que implementa **Clean Architecture** con patrón **CQRS** (Command Query Responsibility Segregation). El proyecto está diseñado para ser una plantilla base escalable y mantenible para APIs empresariales.

### 1.2 Stack Tecnológico

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| .NET | 8.0 | Framework base |
| ASP.NET Core | 8.0 | Web API |
| Entity Framework Core | 8.0 | ORM y migraciones |
| MediatR | 12.x | Implementación CQRS |
| FluentValidation | 11.x | Validación de entrada |
| AutoMapper | 12.x | Mapeo objeto-objeto |
| ASP.NET Core Identity | 8.0 | Autenticación y autorización |
| JWT Bearer | 8.0 | Tokens de autenticación |
| NSwag | 14.x | Documentación OpenAPI |
| NUnit | 3.x | Framework de testing |
| Moq | 4.x | Mocking para tests |

### 1.3 Principios Fundamentales

- **Clean Architecture**: Separación estricta de responsabilidades
- **SOLID Principles**: Aplicados en toda la solución
- **DRY (Don't Repeat Yourself)**: Código reutilizable
- **YAGNI (You Aren't Gonna Need It)**: Implementación pragmática
- **Separation of Concerns**: Cada capa tiene responsabilidades claras
- **Dependency Inversion**: Dependencias hacia abstracciones

---

## 2. Arquitectura del Sistema

### 2.1 Diagrama de Capas

```
┌─────────────────────────────────────────────────────────────┐
│                      PRESENTATION LAYER                      │
│                         (Web API)                            │
│  - Minimal APIs Endpoints                                    │
│  - Middleware (IpBlocking, Exception Handling)               │
│  - Extension Methods                                         │
│  - Services (CurrentUser, HttpContextInfo)                   │
└────────────────────────┬────────────────────────────────────┘
                         │ Depends on ↓
┌────────────────────────▼────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│  - Commands & Queries (CQRS)                                │
│  - Command/Query Handlers                                    │
│  - Validators (FluentValidation)                            │
│  - DTOs & Models                                            │
│  - Interfaces (IApplicationDbContext, IIdentityService)     │
│  - Behaviours (Pipeline)                                    │
│  - Mappings (AutoMapper Profiles)                           │
└────────────────────────┬────────────────────────────────────┘
                         │ Depends on ↓
┌────────────────────────▼────────────────────────────────────┐
│                      DOMAIN LAYER                            │
│  - Entities (AuditLog, Permission, RefreshToken, etc)       │
│  - Value Objects (Colour)                                   │
│  - Domain Events                                            │
│  - Enums (AuthEnums, PriorityLevel)                         │
│  - Constants (Roles, Policies)                              │
│  - Base Classes (BaseEntity, BaseAuditableEntity)           │
└─────────────────────────────────────────────────────────────┘
                         ▲ Implements
┌────────────────────────┴────────────────────────────────────┐
│                  INFRASTRUCTURE LAYER                        │
│  - DbContext (ApplicationDbContext)                         │
│  - Identity (ApplicationUser, IdentityService)              │
│  - Services (JWT, Email, Audit, Security)                   │
│  - Interceptors (Auditable, DomainEvents)                   │
│  - Authorization (PermissionHandler)                        │
│  - Background Jobs (SecurityCleanupJob)                     │
│  - Configurations (Entity Configurations)                   │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Dependency Rule

**Regla fundamental**: Las dependencias solo pueden apuntar hacia adentro (hacia el dominio).

- ✅ **Web** → Application → Domain
- ✅ **Infrastructure** → Application, Domain
- ❌ **Domain** NO depende de nadie
- ❌ **Application** NO depende de Infrastructure o Web

### 2.3 Flujo de Datos

```
HTTP Request
    ↓
Middleware (IpBlocking)
    ↓
Endpoint (Minimal API)
    ↓
MediatR Send(Command/Query)
    ↓
Pipeline Behaviours:
  1. UnhandledExceptionBehaviour
  2. AuthorizationBehaviour
  3. ValidationBehaviour
  4. PerformanceBehaviour
    ↓
Handler (Command/Query Handler)
    ↓
Services (Infrastructure)
    ↓
DbContext (EF Core)
    ↓
Database (SQL Server)
    ↓
Response (Result<T>)
    ↓
Extension Method (ToOkResult/ToCreatedResult)
    ↓
HTTP Response (JSON)
```

---

## 3. Estructura de Capas Detallada

### 3.1 Domain Layer (src/Domain)

**Responsabilidad**: Contiene la lógica de negocio pura, entidades y reglas de dominio.

#### 3.1.1 Estructura de Archivos

```
Domain/
├── Common/
│   ├── BaseEntity.cs              # Clase base con Id
│   ├── BaseAuditableEntity.cs     # Entidad con auditoría
│   ├── BaseEvent.cs               # Eventos de dominio
│   └── ValueObject.cs             # Base para Value Objects
├── Constants/
│   ├── Policies.cs                # Políticas de autorización
│   └── Roles.cs                   # Roles del sistema
├── Entities/
│   ├── AuditLog.cs                # Registro de auditoría
│   ├── IpBlackList.cs             # IPs bloqueadas
│   ├── LoginAttempt.cs            # Intentos de login
│   ├── Permission.cs              # Permisos del sistema
│   ├── RefreshToken.cs            # Tokens de refresco
│   └── RolePermission.cs          # Relación roles-permisos
├── Enums/
│   ├── AuthEnums.cs               # Enums de autenticación
│   └── PriorityLevel.cs           # Niveles de prioridad
├── Exceptions/
│   └── UnsupportedColourException.cs
└── ValueObjects/
    └── Colour.cs                  # Value Object ejemplo
```

#### 3.1.2 Entidades Clave

**BaseEntity.cs**
```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    private readonly List<BaseEvent> _domainEvents = new();
    public IReadOnlyCollection<BaseEvent> DomainEvents => _domainEvents.AsReadOnly();
    
    public void AddDomainEvent(BaseEvent domainEvent) => _domainEvents.Add(domainEvent);
    public void RemoveDomainEvent(BaseEvent domainEvent) => _domainEvents.Remove(domainEvent);
    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

**BaseAuditableEntity.cs**
```csharp
public abstract class BaseAuditableEntity : BaseEntity
{
    public DateTimeOffset Created { get; set; }
    public string? CreatedBy { get; set; }
    public DateTimeOffset LastModified { get; set; }
    public string? LastModifiedBy { get; set; }
}
```

**Características**:
- Entidades con constructores privados (encapsulación)
- Factory methods estáticos para creación
- Propiedades con setters privados
- Validación en el dominio

**Ejemplo: IpBlackList.cs**
```csharp
public class IpBlackList : BaseEntity
{
    public string IpAddress { get; private set; }
    public string Reason { get; private set; }
    public DateTime BlockedDate { get; private set; }
    public DateTime? ExpiryDate { get; private set; }
    public bool IsActive => ExpiryDate == null || DateTime.UtcNow < ExpiryDate;
    
    private IpBlackList() { } // EF Core
    
    public static IpBlackList Block(string ipAddress, string reason, 
        DateTime? expiryDate, string? blockedBy, string? notes, 
        BlackListReason blackListReason)
    {
        return new IpBlackList(ipAddress, reason, DateTime.UtcNow, 
            expiryDate, blockedBy, notes, blackListReason);
    }
    
    public void Unblock() => ExpiryDate = DateTime.UtcNow;
}
```

#### 3.1.3 Constants

**Roles.cs**
```csharp
public static class Roles
{
    public const string Administrator = nameof(Administrator);
    public const string User = nameof(User);
    public const string Manager = nameof(Manager);
}
```

**Policies.cs**
```csharp
public static class Policies
{
    public const string CanPurge = nameof(CanPurge);
    public const string RequireAdministrator = nameof(RequireAdministrator);
}
```

---

### 3.2 Application Layer (src/Application)

**Responsabilidad**: Casos de uso, lógica de aplicación, orquestación.

#### 3.2.1 Estructura de Archivos

```
Application/
├── Common/
│   ├── Behaviours/
│   │   ├── AuthorizationBehaviour.cs      # Autorización en pipeline
│   │   ├── ValidationBehaviour.cs         # Validación en pipeline
│   │   ├── PerformanceBehaviour.cs        # Monitoreo de performance
│   │   └── UnhandledExceptionBehaviour.cs # Manejo de excepciones
│   ├── Exceptions/
│   │   ├── ValidationException.cs
│   │   ├── NotFoundException.cs
│   │   └── ForbiddenAccessException.cs
│   ├── Interfaces/
│   │   ├── IApplicationDbContext.cs       # Abstracción del DbContext
│   │   ├── IIdentityService.cs            # Servicios de identidad
│   │   ├── IUser.cs                       # Usuario actual
│   │   ├── IEmailService.cs
│   │   ├── IJwtTokenGenerator.cs
│   │   ├── IRoleService.cs
│   │   ├── IPermissionService.cs
│   │   ├── IAuditLogService.cs
│   │   ├── IRefreshTokenService.cs
│   │   ├── IIpBlackListService.cs
│   │   ├── ILoginAttemptService.cs
│   │   ├── IAccountLockService.cs
│   │   ├── IHttpContextInfo.cs
│   │   └── ITwoFactorService.cs
│   ├── Mappings/
│   │   └── MappingProfile.cs              # AutoMapper profiles
│   ├── Models/
│   │   ├── Result.cs                      # Result pattern
│   │   ├── Error.cs                       # Error model
│   │   ├── PagedResult.cs                 # Paginación
│   │   ├── IpBlackListDto.cs
│   │   ├── RoleDto.cs
│   │   └── PermissionDto.cs
│   └── Security/
│       └── AuthorizeAttribute.cs          # Atributo de autorización
├── Roles/
│   ├── Commands/
│   │   ├── CreateRole/
│   │   │   ├── CreateRoleCommand.cs
│   │   │   ├── CreateRoleCommandHandler.cs
│   │   │   └── CreateRoleCommandValidator.cs
│   │   ├── UpdateRole/
│   │   ├── DeleteRole/
│   │   ├── AssignRoleToUser/
│   │   └── RemoveRoleFromUser/
│   └── Queries/
│       ├── GetRoles/
│       ├── GetRoleById/
│       └── GetUserRoles/
├── Permissions/
│   ├── Commands/
│   └── Queries/
├── Security/
│   ├── Commands/
│   └── Queries/
├── Users/
│   ├── Commands/
│   └── Queries/
├── DependencyInjection.cs
└── GlobalUsings.cs
```

#### 3.2.2 CQRS Pattern

**Command Example: CreateRoleCommand.cs**
```csharp
public record CreateRoleCommand : IRequest<Result<int>>
{
    public string Name { get; init; } = string.Empty;
}

public class CreateRoleCommandValidator : AbstractValidator<CreateRoleCommand>
{
    public CreateRoleCommandValidator()
    {
        RuleFor(v => v.Name)
            .NotEmpty().WithMessage("El nombre del rol es requerido")
            .MaximumLength(256)
            .Matches("^[a-zA-Z0-9_-]+$");
    }
}

public class CreateRoleCommandHandler : IRequestHandler<CreateRoleCommand, Result<int>>
{
    private readonly IRoleService _roleService;
    private readonly ILogger<CreateRoleCommandHandler> _logger;
    
    public async Task<Result<int>> Handle(CreateRoleCommand request, 
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Creando rol: {RoleName}", request.Name);
        
        var result = await _roleService.CreateRoleAsync(request.Name);
        
        if (!result.Succeeded)
        {
            _logger.LogWarning("Error al crear rol: {Errors}", 
                string.Join(", ", result.Errors));
            return Result.Failure<int>(new Error("RoleCreation.Failed", 
                result.Errors.FirstOrDefault() ?? "Error desconocido"));
        }
        
        _logger.LogInformation("Rol creado exitosamente: {RoleName}", request.Name);
        return Result.Success(1);
    }
}
```

**Query Example: GetRolesQuery.cs**
```csharp
public record GetRolesQuery : IRequest<Result<List<RoleDto>>>;

public class GetRolesQueryHandler : IRequestHandler<GetRolesQuery, Result<List<RoleDto>>>
{
    private readonly IRoleService _roleService;
    
    public async Task<Result<List<RoleDto>>> Handle(GetRolesQuery request, 
        CancellationToken cancellationToken)
    {
        var roles = await _roleService.GetAllRolesAsync();
        return Result.Success(roles);
    }
}
```

#### 3.2.3 Pipeline Behaviours

Los behaviours se ejecutan en orden para cada request:

**1. UnhandledExceptionBehaviour** - Captura excepciones no manejadas
**2. AuthorizationBehaviour** - Valida roles y políticas
**3. ValidationBehaviour** - Ejecuta FluentValidation
**4. PerformanceBehaviour** - Monitorea requests lentos (>500ms)

**AuthorizationBehaviour.cs** (Simplificado)
```csharp
public class AuthorizationBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    private readonly IUser _user;
    private readonly IIdentityService _identityService;
    
    public async Task<TResponse> Handle(TRequest request, 
        RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
    {
        var authorizeAttributes = request.GetType()
            .GetCustomAttributes<AuthorizeAttribute>();
        
        if (authorizeAttributes.Any())
        {
            if (_user.Id == null)
                throw new UnauthorizedAccessException();
            
            // Validar roles
            var rolesAttributes = authorizeAttributes.Where(a => !string.IsNullOrWhiteSpace(a.Roles));
            foreach (var roles in rolesAttributes.Select(a => a.Roles.Split(',')))
            {
                foreach (var role in roles)
                {
                    if (await _identityService.IsInRoleAsync(_user.Id, role.Trim()))
                        goto authorized;
                }
            }
            throw new ForbiddenAccessException();
            
            authorized:
            // Validar políticas
            var policyAttributes = authorizeAttributes.Where(a => !string.IsNullOrWhiteSpace(a.Policy));
            foreach (var policy in policyAttributes.Select(a => a.Policy))
            {
                if (!await _identityService.AuthorizeAsync(_user.Id, policy))
                    throw new ForbiddenAccessException();
            }
        }
        
        return await next();
    }
}
```

#### 3.2.4 Result Pattern

```csharp
public class Result
{
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public Error Error { get; }
    
    public static Result Success() => new(true, Error.None);
    public static Result<TValue> Success<TValue>(TValue value) => new(value, true, Error.None);
    public static Result Failure(Error error) => new(false, error);
    public static Result<TValue> Failure<TValue>(Error error) => new(default, false, error);
}

public class Result<TValue> : Result
{
    private readonly TValue? _value;
    public TValue Value => IsSuccess ? _value! : throw new InvalidOperationException();
    public TValue Data => Value;
}
```

**Ventajas**:
- Manejo explícito de errores
- No usa excepciones para flujo de control
- Type-safe
- Composable

---

### 3.3 Infrastructure Layer (src/Infrastructure)

**Responsabilidad**: Implementaciones concretas, acceso a datos, servicios externos.

#### 3.3.1 Estructura de Archivos

```
Infrastructure/
├── Authorization/
│   ├── PermissionAuthorizationHandler.cs
│   └── PermissionRequirement.cs
├── BackgroundJobs/
│   └── SecurityCleanupJob.cs
├── Data/
│   ├── Configurations/
│   │   ├── AuditLogConfiguration.cs
│   │   ├── PermissionConfiguration.cs
│   │   ├── RefreshTokenConfiguration.cs
│   │   └── ...
│   ├── Interceptors/
│   │   ├── AuditableEntityInterceptor.cs
│   │   └── DispatchDomainEventsInterceptor.cs
│   ├── Migrations/
│   ├── ApplicationDbContext.cs
│   └── ApplicationDbContextInitialiser.cs
├── Identity/
│   ├── ApplicationUser.cs
│   ├── IdentityService.cs
│   └── IdentityResultExtensions.cs
├── Services/
│   ├── AccountLockService.cs
│   ├── AuditLogService.cs
│   ├── AuthenticationOperations.cs
│   ├── BrevoEmailService.cs
│   ├── IpBlackListService.cs
│   ├── JwtTokenGenerator.cs
│   ├── LoginAttemptService.cs
│   ├── PermissionService.cs
│   ├── RefreshTokenService.cs
│   ├── RoleService.cs
│   └── TwoFactorService.cs
├── DependencyInjection.cs
└── GlobalUsings.cs
```

#### 3.3.2 ApplicationDbContext

```csharp
public class ApplicationDbContext : IdentityDbContext<ApplicationUser>, IApplicationDbContext
{
    public DbSet<AuditLog> AuditLogs => Set<AuditLog>();
    public DbSet<Permission> Permissions => Set<Permission>();
    public DbSet<RolePermission> RolePermissions => Set<RolePermission>();
    public DbSet<RefreshToken> RefreshTokens => Set<RefreshToken>();
    public DbSet<IpBlackList> IpBlackLists => Set<IpBlackList>();
    public DbSet<LoginAttempt> LoginAttempts => Set<LoginAttempt>();
    
    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly());
        base.OnModelCreating(builder);
    }
}
```

**Características**:
- Implementa IApplicationDbContext (Application layer)
- Hereda de IdentityDbContext para ASP.NET Core Identity
- Configuraciones mediante Fluent API en archivos separados
- Interceptors para auditoría y eventos de dominio

#### 3.3.3 Interceptors

**AuditableEntityInterceptor.cs**
```csharp
public class AuditableEntityInterceptor : SaveChangesInterceptor
{
    private readonly IUser _user;
    private readonly TimeProvider _dateTime;
    
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData, InterceptionResult<int> result, 
        CancellationToken cancellationToken = default)
    {
        UpdateEntities(eventData.Context);
        return base.SavingChangesAsync(eventData, result, cancellationToken);
    }
    
    public void UpdateEntities(DbContext? context)
    {
        if (context == null) return;
        
        foreach (var entry in context.ChangeTracker.Entries<BaseAuditableEntity>())
        {
            if (entry.State == EntityState.Added)
            {
                entry.Entity.CreatedBy = _user.Id;
                entry.Entity.Created = _dateTime.GetUtcNow();
            }
            
            if (entry.State is EntityState.Added or EntityState.Modified)
            {
                entry.Entity.LastModifiedBy = _user.Id;
                entry.Entity.LastModified = _dateTime.GetUtcNow();
            }
        }
    }
}
```

**Ventajas**:
- Auditoría automática sin código repetitivo
- Centralizado en un solo lugar
- Transparente para los handlers



#### 3.3.4 Servicios de Seguridad

**JwtTokenGenerator.cs**
```csharp
public class JwtTokenGenerator : IJwtTokenGenerator
{
    public string GenerateToken(string userId, string email, 
        IEnumerable<string>? roles = null, 
        IEnumerable<string>? permissions = null, 
        bool requiresTwoFactorVerification = false)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, userId),
            new(JwtRegisteredClaimNames.Email, email),
            new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
            new(ClaimTypes.NameIdentifier, userId),
            new("2fa_pending", requiresTwoFactorVerification.ToString().ToLower())
        };
        
        // Agregar roles como claims
        if (roles != null)
            foreach (var role in roles)
                claims.Add(new Claim(ClaimTypes.Role, role));
        
        // Agregar permisos como claims
        if (permissions != null)
            foreach (var permission in permissions)
                claims.Add(new Claim("permission", permission));
        
        var token = new JwtSecurityToken(
            issuer: _configuration["Jwt:Issuer"],
            audience: _configuration["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(int.Parse(_configuration["Jwt:ExpireMinutes"] ?? "60")),
            signingCredentials: new SigningCredentials(
                new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_configuration["Jwt:Key"]!)),
                SecurityAlgorithms.HmacSha256)
        );
        
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

**RefreshTokenService.cs** - Gestión de tokens de refresco
- Generación de tokens seguros (64 bytes random)
- Validación con verificación de IP
- Rotación automática (revoca el anterior al generar uno nuevo)
- Limpieza de tokens expirados

**IpBlackListService.cs** - Lista negra de IPs
- Bloqueo manual y automático
- Bloqueos temporales y permanentes
- Verificación en middleware

**LoginAttemptService.cs** - Tracking de intentos
- Registro de todos los intentos (exitosos y fallidos)
- Rate limiting por IP
- Detección de patrones sospechosos

**AccountLockService.cs** - Bloqueo de cuentas
- Bloqueo tras N intentos fallidos
- Lockout temporal configurable
- Reseteo automático de contadores

#### 3.3.5 Background Jobs

**SecurityCleanupJob.cs**
```csharp
public class SecurityCleanupJob : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await Task.Delay(TimeSpan.FromHours(1), stoppingToken);
                
                // Limpiar tokens expirados
                var tokensDeleted = await _refreshTokenService.CleanupExpiredTokensAsync();
                _logger.LogInformation("Tokens expirados eliminados: {Count}", tokensDeleted);
                
                // Limpiar bloqueos de IP expirados
                var blocksDeleted = await _ipBlackListService.CleanupExpiredBlocksAsync();
                _logger.LogInformation("Bloqueos de IP expirados: {Count}", blocksDeleted);
                
                // Limpiar intentos de login antiguos (>30 días)
                var attemptsDeleted = await _loginAttemptService.CleanupOldAttemptsAsync(30);
                _logger.LogInformation("Intentos de login antiguos eliminados: {Count}", attemptsDeleted);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error en SecurityCleanupJob");
            }
        }
    }
}
```

---

### 3.4 Web Layer (src/Web)

**Responsabilidad**: Presentación, endpoints HTTP, middleware.

#### 3.4.1 Estructura de Archivos

```
Web/
├── Endpoints/
│   ├── Authentication.cs          # Endpoints de autenticación
│   ├── Permissions.cs             # CRUD de permisos
│   ├── Roles.cs                   # CRUD de roles
│   └── Security.cs                # Endpoints de seguridad
├── Infrastructure/
│   ├── CustomExceptionHandler.cs  # Manejo global de excepciones
│   ├── EndpointGroupBase.cs       # Clase base para endpoints
│   ├── IEndpointRouteBuilderExtensions.cs
│   ├── MethodInfoExtensions.cs
│   ├── ResultExtensions.cs        # Conversión Result → IResult
│   └── WebApplicationExtensions.cs
├── Middleware/
│   └── IpBlockingMiddleware.cs    # Bloqueo de IPs
├── Services/
│   ├── CurrentUser.cs             # Usuario actual (IUser)
│   └── HttpContextInfo.cs         # Info del contexto HTTP
├── Pages/                         # Razor Pages (error handling)
├── wwwroot/                       # Archivos estáticos
├── appsettings.json
├── appsettings.Development.json
├── appsettings.Production.json
├── DependencyInjection.cs
├── Program.cs                     # Entry point
└── Web.csproj
```

#### 3.4.2 Minimal APIs

**Ejemplo: Roles.cs**
```csharp
public class Roles : EndpointGroupBase
{
    public override void Map(WebApplication app)
    {
        var group = app.MapGroup(this)
            .RequireAuthorization(Policies.RequireAdministrator);
        
        group.MapGet("/", GetRoles);
        group.MapGet("/{roleId}", GetRoleById);
        group.MapPost("/", CreateRole);
        group.MapPut("/{roleId}", UpdateRole);
        group.MapDelete("/{roleId}", DeleteRole);
        group.MapPost("/assign", AssignRoleToUser);
    }
    
    public async Task<IResult> GetRoles(ISender sender)
    {
        var result = await sender.Send(new GetRolesQuery());
        return result.ToOkResult();
    }
    
    public async Task<IResult> CreateRole(ISender sender, CreateRoleCommand command)
    {
        var result = await sender.Send(command);
        return result.ToCreatedResult($"/api/roles/{result.Value}");
    }
    
    public async Task<IResult> UpdateRole(ISender sender, string roleId, UpdateRoleCommand command)
    {
        if (roleId != command.RoleId)
            return Results.BadRequest("Role ID mismatch");
        
        var result = await sender.Send(command);
        return result.ToNoContentResult();
    }
}
```

**Ventajas de Minimal APIs**:
- Menos boilerplate que Controllers
- Performance superior
- Más explícito y funcional
- Fácil testing

#### 3.4.3 Extension Methods

**ResultExtensions.cs**
```csharp
public static class ResultExtensions
{
    public static IResult ToOkResult<T>(this Result<T> result)
    {
        if (result.IsSuccess)
            return Results.Ok(result.Value);
        
        return result.Error.Code switch
        {
            var code when code.Contains("NotFound") => Results.NotFound(result.Error),
            var code when code.Contains("Unauthorized") => Results.Unauthorized(),
            var code when code.Contains("Forbidden") => Results.Forbid(),
            _ => Results.BadRequest(result.Error)
        };
    }
    
    public static IResult ToCreatedResult<T>(this Result<T> result, string location)
    {
        if (result.IsSuccess)
            return Results.Created(location, result.Value);
        
        return Results.BadRequest(result.Error);
    }
    
    public static IResult ToNoContentResult(this Result result)
    {
        if (result.IsSuccess)
            return Results.NoContent();
        
        return result.Error.Code switch
        {
            var code when code.Contains("NotFound") => Results.NotFound(result.Error),
            _ => Results.BadRequest(result.Error)
        };
    }
}
```

#### 3.4.4 Middleware

**IpBlockingMiddleware.cs**
```csharp
public class IpBlockingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<IpBlockingMiddleware> _logger;
    
    public async Task InvokeAsync(HttpContext context, IIpBlackListService ipBlackListService)
    {
        var ipAddress = context.Connection.RemoteIpAddress?.ToString();
        
        if (!string.IsNullOrEmpty(ipAddress))
        {
            var isBlocked = await ipBlackListService.IsIpBlockedAsync(ipAddress);
            
            if (isBlocked)
            {
                var blockInfo = await ipBlackListService.GetBlockInfoAsync(ipAddress);
                _logger.LogWarning("Intento de acceso desde IP bloqueada: {IpAddress}", ipAddress);
                
                context.Response.StatusCode = StatusCodes.Status403Forbidden;
                await context.Response.WriteAsJsonAsync(new
                {
                    error = "Acceso denegado",
                    message = "Tu dirección IP ha sido bloqueada",
                    reason = blockInfo?.Reason,
                    blockedDate = blockInfo?.BlockedDate,
                    expiryDate = blockInfo?.ExpiryDate
                });
                return;
            }
        }
        
        await _next(context);
    }
}
```

**Orden de Middleware (CRÍTICO)**:
```csharp
app.UseHealthChecks("/health");
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseCors("DevelopmentCors");

// ⚠️ DEBE estar ANTES de Authentication
app.UseMiddleware<IpBlockingMiddleware>();

app.UseAuthentication();
app.UseAuthorization();

app.UseSwaggerUi3();
app.UseExceptionHandler();
app.MapEndpoints();
```

#### 3.4.5 Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// Cargar variables de entorno desde .env
LoadEnvironmentVariables();

// Registrar servicios por capa
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructureServices(builder.Configuration);
builder.Services.AddWebServices();

var app = builder.Build();

// Inicializar base de datos en desarrollo
if (app.Environment.IsDevelopment())
{
    await app.InitialiseDatabaseAsync();
}

// Configurar pipeline
ConfigureMiddleware(app);

app.Run();
```

---

## 4. Sistema de Seguridad

### 4.1 Arquitectura de Seguridad Multicapa

```
┌─────────────────────────────────────────────────────────────┐
│                    CAPA 1: IP BLOCKING                       │
│  - IpBlockingMiddleware                                      │
│  - Verifica IP contra blacklist                             │
│  - Bloqueo antes de autenticación                           │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                 CAPA 2: RATE LIMITING                        │
│  - LoginAttemptService                                       │
│  - Máximo 5 intentos por IP en 15 minutos                   │
│  - Tracking de todos los intentos                           │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│              CAPA 3: AUTHENTICATION (JWT)                    │
│  - Validación de credenciales                               │
│  - Generación de JWT con roles y permisos                   │
│  - Refresh token con rotación                               │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│           CAPA 4: TWO-FACTOR AUTHENTICATION                  │
│  - Código de 6 dígitos                                      │
│  - Expiración de 5 minutos                                  │
│  - Envío por email (Brevo)                                  │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│         CAPA 5: AUTHORIZATION (RBAC + Permissions)           │
│  - Roles: Administrator, Manager, User                       │
│  - Permisos granulares por módulo                           │
│  - Validación en pipeline (AuthorizationBehaviour)          │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                  CAPA 6: AUDIT LOGGING                       │
│  - Registro de todas las acciones                           │
│  - IP, UserAgent, Timestamp                                 │
│  - Status (SUCCESS/FAILURE)                                 │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Flujo de Autenticación Completo

```mermaid
sequenceDiagram
    participant C as Cliente
    participant MW as IpBlockingMiddleware
    participant EP as Endpoint
    participant H as LoginHandler
    participant LA as LoginAttemptService
    participant AUTH as AuthenticationOperations
    participant AL as AccountLockService
    participant 2FA as TwoFactorService
    participant JWT as JwtTokenGenerator
    participant RT as RefreshTokenService
    participant AUDIT as AuditLogService
    
    C->>MW: POST /login {email, password}
    MW->>MW: Verificar IP no bloqueada
    MW->>EP: Continuar
    EP->>H: MediatR.Send(LoginCommand)
    
    Note over H,LA: Rate Limiting
    H->>LA: GetRecentAttemptsByIpAsync(ip, 15min)
    LA-->>H: 3 intentos (< 5, OK)
    
    Note over H,AUTH: Verificar Credenciales
    H->>AUTH: VerifyCredentialsAsync(email, password)
    AUTH-->>H: {isValid: true, userId, email}
    
    Note over H,AL: Verificar Cuenta No Bloqueada
    H->>AL: GetAccountLockStatusAsync(userId)
    AL-->>H: {isLocked: false}
    
    Note over H,2FA: Verificar 2FA Habilitado
    H->>2FA: IsTwoFactorEnabledAsync(userId)
    2FA-->>H: true
    
    Note over H,JWT: Generar Token Temporal
    H->>JWT: GenerateToken(userId, requires2FA: true)
    JWT-->>H: tempToken
    
    Note over H,2FA: Enviar Código 2FA
    H->>2FA: GenerateAndSendTwoFactorCodeAsync(userId)
    2FA-->>H: true
    
    Note over H,LA: Registrar Intento
    H->>LA: RecordAttemptAsync(email, ip, true)
    
    Note over H,AUDIT: Auditar
    H->>AUDIT: LogActionAsync("LOGIN_PENDING_2FA")
    
    H-->>C: {success: true, token: tempToken, requires2FA: true}
    
    C->>EP: POST /verify-2fa {code, token}
    EP->>H: MediatR.Send(Verify2FACommand)
    
    H->>2FA: ValidateTwoFactorCodeAsync(userId, code)
    2FA-->>H: true
    
    H->>JWT: GenerateToken(userId, requires2FA: false, roles, permissions)
    JWT-->>H: finalToken
    
    H->>RT: GenerateRefreshTokenAsync(userId, ip)
    RT-->>H: refreshToken
    
    H->>AL: ResetFailedAttemptsAsync(userId)
    H->>AUDIT: LogActionAsync("LOGIN_SUCCESS")
    
    H-->>C: {token, refreshToken, user}
```

### 4.3 Sistema RBAC (Role-Based Access Control)

#### 4.3.1 Modelo de Datos

```
AspNetUsers (1) ──────── (N) AspNetUserRoles (N) ──────── (1) AspNetRoles
                                                                    │
                                                                    │ (1)
                                                                    │
                                                                    ↓
                                                            RolePermissions (N)
                                                                    │
                                                                    │ (N)
                                                                    ↓
                                                              Permissions (1)
```

#### 4.3.2 Estructura de Permisos

**Convención de nombres**: `{module}.{action}`

Ejemplos:
- `users.create`
- `users.read`
- `users.update`
- `users.delete`
- `roles.manage`
- `permissions.assign`
- `audit.view`
- `security.manage`

#### 4.3.3 Validación de Permisos

**Opción 1: En el Handler (Atributo)**
```csharp
[Authorize(Roles = Roles.Administrator)]
public record CreateUserCommand : IRequest<Result<int>>
{
    public string Email { get; init; } = string.Empty;
    public string Password { get; init; } = string.Empty;
}
```

**Opción 2: En el Endpoint (Política)**
```csharp
group.MapPost("/", CreateUser)
    .RequireAuthorization(Policies.RequireAdministrator);
```

**Opción 3: Por Permiso (Claims)**
```csharp
public class PermissionAuthorizationHandler : AuthorizationHandler<PermissionRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, 
        PermissionRequirement requirement)
    {
        var permissionClaim = context.User.FindFirst(c => 
            c.Type == "permission" && c.Value == requirement.Permission);
        
        if (permissionClaim != null)
            context.Succeed(requirement);
        
        return Task.CompletedTask;
    }
}
```

### 4.4 Protección Anti Fuerza Bruta

#### 4.4.1 Estrategia de Defensa

**Nivel 1: Rate Limiting por IP**
- Máximo 5 intentos en 15 minutos
- Rechazo temporal sin bloqueo permanente

**Nivel 2: Bloqueo de Cuenta**
- Tras 5 intentos fallidos consecutivos
- Lockout de 15 minutos
- Reseteo automático tras login exitoso

**Nivel 3: Bloqueo Automático de IP**
- Tras 10 intentos fallidos en 1 hora
- Bloqueo de 24 horas
- Registro en IpBlackList

**Nivel 4: Bloqueo Manual**
- Administradores pueden bloquear IPs
- Bloqueos permanentes o temporales
- Razones documentadas

#### 4.4.2 Configuración

```json
{
  "Security": {
    "RateLimiting": {
      "MaxAttemptsPerIp": 5,
      "WindowMinutes": 15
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
    },
    "RefreshToken": {
      "ExpirationDays": 7,
      "MaxActiveTokensPerUser": 5
    }
  }
}
```

### 4.5 JWT Token Structure

```json
{
  "sub": "user-id-guid",
  "email": "user@example.com",
  "jti": "token-unique-id",
  "role": ["Administrator", "Manager"],
  "permission": [
    "users.create",
    "users.read",
    "users.update",
    "roles.manage"
  ],
  "2fa_pending": "false",
  "iss": "SAPFIAI",
  "aud": "SAPFIAI-Users",
  "exp": 1708531200,
  "iat": 1708527600
}
```

**Características**:
- Algoritmo: HS256 (HMAC-SHA256)
- Expiración: 15-60 minutos (configurable)
- Claims estándar + custom claims
- Validación de issuer, audience y lifetime

### 4.6 Refresh Token Strategy

**Características**:
- Token aleatorio de 64 bytes (base64)
- Expiración: 7 días (configurable)
- Rotación automática (revoca el anterior)
- Máximo 5 tokens activos por usuario
- Tracking de IP de creación y revocación
- Revocación en cascada

**Flujo de Rotación**:
```
1. Cliente envía refreshToken
2. Validar token (no revocado, no expirado, IP match)
3. Generar nuevo accessToken
4. Generar nuevo refreshToken
5. Revocar refreshToken anterior (marcar como reemplazado)
6. Retornar ambos tokens
```

### 4.7 Auditoría Completa

**Eventos Auditados**:
- `LOGIN_SUCCESS` / `LOGIN_FAILED`
- `LOGIN_PENDING_2FA`
- `2FA_VERIFIED` / `2FA_FAILED`
- `LOGOUT`
- `REFRESH_TOKEN_USED`
- `PASSWORD_RESET_REQUESTED`
- `PASSWORD_CHANGED`
- `ROLE_ASSIGNED` / `ROLE_REMOVED`
- `PERMISSION_ASSIGNED` / `PERMISSION_REMOVED`
- `IP_BLOCKED` / `IP_UNBLOCKED`
- `ACCOUNT_LOCKED` / `ACCOUNT_UNLOCKED`

**Información Capturada**:
```csharp
public class AuditLog : BaseEntity
{
    public string UserId { get; private set; }
    public string Action { get; private set; }
    public string? IpAddress { get; private set; }
    public string? UserAgent { get; private set; }
    public DateTime Timestamp { get; private set; }
    public string? Details { get; private set; }
    public string Status { get; private set; }  // SUCCESS, FAILURE
    public string? ErrorMessage { get; private set; }
    public string? ResourceId { get; private set; }
    public string? ResourceType { get; private set; }
}
```



---

## 5. Patrones de Arquitectura y Diseño

### 5.1 Clean Architecture

**Principio fundamental**: Dependency Rule - Las dependencias apuntan hacia adentro.

**Beneficios implementados**:
- ✅ Testabilidad: Lógica de negocio independiente de frameworks
- ✅ Independencia de UI: Puede cambiar de Web API a gRPC sin afectar lógica
- ✅ Independencia de BD: Puede cambiar de SQL Server a PostgreSQL
- ✅ Independencia de frameworks: No acoplado a ASP.NET Core
- ✅ Mantenibilidad: Cambios localizados por capa

### 5.2 CQRS (Command Query Responsibility Segregation)

**Implementación con MediatR**:

```csharp
// Command - Modifica estado
public record CreateRoleCommand : IRequest<Result<int>>
{
    public string Name { get; init; } = string.Empty;
}

// Query - Solo lectura
public record GetRolesQuery : IRequest<Result<List<RoleDto>>>;
```

**Ventajas**:
- Separación clara entre lectura y escritura
- Optimización independiente
- Escalabilidad (diferentes bases de datos para lectura/escritura)
- Código más mantenible

### 5.3 Repository Pattern

**Implementación mediante DbContext**:
```csharp
public interface IApplicationDbContext
{
    DbSet<AuditLog> AuditLogs { get; }
    DbSet<Permission> Permissions { get; }
    DbSet<T> Set<T>() where T : class;
    Task<int> SaveChangesAsync(CancellationToken cancellationToken);
}
```

**Ventajas**:
- Abstracción del acceso a datos
- Facilita testing (mocking)
- Cambio de ORM sin afectar Application layer

### 5.4 Unit of Work Pattern

**Implementación mediante DbContext.SaveChangesAsync()**:
- Todas las operaciones en una transacción
- Commit explícito
- Rollback automático en caso de error

### 5.5 Result Pattern

**Evita excepciones para flujo de control**:
```csharp
public async Task<Result<User>> GetUserAsync(int id)
{
    var user = await _context.Users.FindAsync(id);
    
    if (user == null)
        return Result.Failure<User>(new Error("User.NotFound", "Usuario no encontrado"));
    
    return Result.Success(user);
}
```

**Ventajas**:
- Manejo explícito de errores
- Type-safe
- Composable
- Performance (no stack unwinding)

### 5.6 Factory Pattern

**Implementación en entidades**:
```csharp
public class IpBlackList : BaseEntity
{
    private IpBlackList() { } // Constructor privado
    
    public static IpBlackList Block(string ipAddress, string reason, 
        DateTime? expiryDate, string? blockedBy, string? notes, 
        BlackListReason blackListReason)
    {
        // Validaciones
        Guard.Against.NullOrEmpty(ipAddress);
        Guard.Against.NullOrEmpty(reason);
        
        return new IpBlackList(ipAddress, reason, DateTime.UtcNow, 
            expiryDate, blockedBy, notes, blackListReason);
    }
}
```

### 5.7 Strategy Pattern

**Implementación en Behaviours**:
```csharp
services.AddMediatR(cfg => {
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(UnhandledExceptionBehaviour<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(AuthorizationBehaviour<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehaviour<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(PerformanceBehaviour<,>));
});
```

### 5.8 Decorator Pattern

**Implementación en Pipeline Behaviours**:
Cada behaviour "decora" el siguiente en la cadena.

### 5.9 Dependency Injection Pattern

**Implementación nativa de .NET**:
```csharp
// Application Layer
services.AddMediatR(Assembly.GetExecutingAssembly());
services.AddAutoMapper(Assembly.GetExecutingAssembly());
services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());

// Infrastructure Layer
services.AddScoped<IApplicationDbContext>(provider => 
    provider.GetRequiredService<ApplicationDbContext>());
services.AddScoped<IIdentityService, IdentityService>();
services.AddScoped<IJwtTokenGenerator, JwtTokenGenerator>();

// Web Layer
services.AddScoped<IUser, CurrentUser>();
services.AddScoped<IHttpContextInfo, HttpContextInfo>();
```

### 5.10 Specification Pattern

**Implementación mediante LINQ**:
```csharp
public async Task<List<AuditLog>> GetAuditLogsAsync(
    string? userId = null,
    string? action = null,
    DateTime? startDate = null,
    DateTime? endDate = null)
{
    var query = _context.AuditLogs.AsQueryable();
    
    if (!string.IsNullOrEmpty(userId))
        query = query.Where(x => x.UserId == userId);
    
    if (!string.IsNullOrEmpty(action))
        query = query.Where(x => x.Action == action);
    
    if (startDate.HasValue)
        query = query.Where(x => x.Timestamp >= startDate.Value);
    
    if (endDate.HasValue)
        query = query.Where(x => x.Timestamp <= endDate.Value);
    
    return await query.OrderByDescending(x => x.Timestamp).ToListAsync();
}
```

### 5.11 Builder Pattern

**Implementación en FluentValidation**:
```csharp
public class CreateRoleCommandValidator : AbstractValidator<CreateRoleCommand>
{
    public CreateRoleCommandValidator()
    {
        RuleFor(v => v.Name)
            .NotEmpty().WithMessage("El nombre del rol es requerido")
            .MaximumLength(256).WithMessage("El nombre no puede exceder 256 caracteres")
            .Matches("^[a-zA-Z0-9_-]+$").WithMessage("Solo letras, números, guiones y guiones bajos");
    }
}
```

### 5.12 Observer Pattern

**Implementación en Domain Events**:
```csharp
public abstract class BaseEntity
{
    private readonly List<BaseEvent> _domainEvents = new();
    
    public void AddDomainEvent(BaseEvent domainEvent) => _domainEvents.Add(domainEvent);
    public void ClearDomainEvents() => _domainEvents.Clear();
}

// Interceptor que despacha eventos
public class DispatchDomainEventsInterceptor : SaveChangesInterceptor
{
    public override async ValueTask<int> SavedChangesAsync(...)
    {
        await DispatchEventsAsync(eventData.Context);
        return await base.SavedChangesAsync(...);
    }
}
```

---

## 6. Pipeline de Procesamiento

### 6.1 MediatR Pipeline

```
Request (Command/Query)
    ↓
┌─────────────────────────────────────┐
│  UnhandledExceptionBehaviour        │  ← Captura excepciones no manejadas
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  AuthorizationBehaviour             │  ← Valida [Authorize] attributes
│  - Verifica autenticación           │
│  - Valida roles                     │
│  - Valida políticas                 │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  ValidationBehaviour                │  ← Ejecuta FluentValidation
│  - Valida reglas de negocio         │
│  - Lanza ValidationException        │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  PerformanceBehaviour               │  ← Monitorea performance
│  - Inicia Stopwatch                 │
│  - Log si > 500ms                   │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  Handler (Command/Query Handler)    │  ← Lógica de negocio
└────────────┬────────────────────────┘
             ↓
Response (Result<T>)
```

### 6.2 Ejemplo Completo de Flujo

**Request**:
```http
POST /api/roles
Authorization: Bearer eyJhbGc...
Content-Type: application/json

{
  "name": "Manager"
}
```

**Procesamiento**:

1. **IpBlockingMiddleware**: Verifica IP no bloqueada
2. **Authentication Middleware**: Valida JWT, extrae claims
3. **Endpoint**: Recibe request, envía a MediatR
4. **UnhandledExceptionBehaviour**: Wrapper try-catch
5. **AuthorizationBehaviour**: 
   - Verifica `[Authorize(Roles = "Administrator")]`
   - Usuario tiene rol Administrator ✓
6. **ValidationBehaviour**:
   - Ejecuta `CreateRoleCommandValidator`
   - Valida: NotEmpty, MaxLength, Regex ✓
7. **PerformanceBehaviour**: Inicia timer
8. **CreateRoleCommandHandler**:
   - Llama a `IRoleService.CreateRoleAsync()`
   - Retorna `Result<int>`
9. **PerformanceBehaviour**: Detiene timer (120ms, OK)
10. **Endpoint**: Convierte `Result<int>` a `IResult`
11. **Response**: `201 Created` con Location header

---

## 7. Gestión de Datos

### 7.1 Entity Framework Core

**Configuración**:
```csharp
services.AddDbContext<ApplicationDbContext>((sp, options) =>
{
    options.AddInterceptors(sp.GetServices<ISaveChangesInterceptor>());
    options.UseSqlServer(connectionString);
});
```

**Interceptors registrados**:
- `AuditableEntityInterceptor`: Auditoría automática
- `DispatchDomainEventsInterceptor`: Despacho de eventos

### 7.2 Configuraciones Fluent API

**Ejemplo: PermissionConfiguration.cs**
```csharp
public class PermissionConfiguration : IEntityTypeConfiguration<Permission>
{
    public void Configure(EntityTypeBuilder<Permission> builder)
    {
        builder.ToTable("Permissions");
        
        builder.HasKey(p => p.Id);
        
        builder.Property(p => p.Name)
            .IsRequired()
            .HasMaxLength(100);
        
        builder.Property(p => p.Description)
            .HasMaxLength(500);
        
        builder.Property(p => p.Module)
            .IsRequired()
            .HasMaxLength(50);
        
        builder.HasIndex(p => p.Name)
            .IsUnique();
        
        builder.HasMany(p => p.RolePermissions)
            .WithOne(rp => rp.Permission)
            .HasForeignKey(rp => rp.PermissionId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### 7.3 Migraciones

**Crear migración**:
```bash
dotnet ef migrations add "AddSecurityFeatures" \
  --project src/Infrastructure \
  --startup-project src/Web \
  --output-dir Data/Migrations
```

**Aplicar migración**:
```bash
dotnet ef database update \
  --project src/Infrastructure \
  --startup-project src/Web
```

**Generar script SQL**:
```bash
dotnet ef migrations script \
  --project src/Infrastructure \
  --startup-project src/Web \
  --output migration.sql
```

### 7.4 Inicialización de Datos

**ApplicationDbContextInitialiser.cs**:
```csharp
public async Task InitialiseAsync()
{
    try
    {
        await _context.Database.MigrateAsync();
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error al inicializar base de datos");
        throw;
    }
}

public async Task SeedAsync()
{
    try
    {
        await TrySeedAsync();
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error al sembrar datos iniciales");
        throw;
    }
}

private async Task TrySeedAsync()
{
    // Crear rol Administrator si no existe
    var administratorRole = new IdentityRole(Roles.Administrator);
    if (!await _roleManager.RoleExistsAsync(Roles.Administrator))
    {
        await _roleManager.CreateAsync(administratorRole);
    }
    
    // Crear usuario administrador
    var administrator = new ApplicationUser 
    { 
        UserName = "admin@localhost", 
        Email = "admin@localhost" 
    };
    
    if (_userManager.Users.All(u => u.UserName != administrator.UserName))
    {
        await _userManager.CreateAsync(administrator, "Administrator1!");
        await _userManager.AddToRoleAsync(administrator, Roles.Administrator);
    }
}
```

---

## 8. Inyección de Dependencias

### 8.1 Registro por Capa

**Application Layer (DependencyInjection.cs)**:
```csharp
public static IServiceCollection AddApplicationServices(this IServiceCollection services)
{
    services.AddAutoMapper(Assembly.GetExecutingAssembly());
    services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());
    
    services.AddMediatR(cfg => {
        cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());
        cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(UnhandledExceptionBehaviour<,>));
        cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(AuthorizationBehaviour<,>));
        cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehaviour<,>));
        cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(PerformanceBehaviour<,>));
    });
    
    return services;
}
```

**Infrastructure Layer (DependencyInjection.cs)**:
```csharp
public static IServiceCollection AddInfrastructureServices(
    this IServiceCollection services, IConfiguration configuration)
{
    // DbContext
    services.AddDbContext<ApplicationDbContext>(...);
    services.AddScoped<IApplicationDbContext>(provider => 
        provider.GetRequiredService<ApplicationDbContext>());
    
    // Interceptors
    services.AddScoped<ISaveChangesInterceptor, AuditableEntityInterceptor>();
    services.AddScoped<ISaveChangesInterceptor, DispatchDomainEventsInterceptor>();
    
    // Identity
    services.AddIdentityCore<ApplicationUser>()
        .AddRoles<IdentityRole>()
        .AddEntityFrameworkStores<ApplicationDbContext>();
    
    // Authentication
    services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddJwtBearer(options => { ... });
    
    // Authorization
    services.AddAuthorizationBuilder();
    services.AddSingleton<IAuthorizationHandler, PermissionAuthorizationHandler>();
    
    // Services
    services.AddTransient<IIdentityService, IdentityService>();
    services.AddScoped<IJwtTokenGenerator, JwtTokenGenerator>();
    services.AddScoped<IRefreshTokenService, RefreshTokenService>();
    services.AddScoped<IIpBlackListService, IpBlackListService>();
    services.AddScoped<ILoginAttemptService, LoginAttemptService>();
    services.AddScoped<IAccountLockService, AccountLockService>();
    services.AddScoped<IRoleService, RoleService>();
    services.AddScoped<IPermissionService, PermissionService>();
    services.AddScoped<IAuditLogService, AuditLogService>();
    services.AddScoped<ITwoFactorService, TwoFactorService>();
    services.AddHttpClient<IEmailService, BrevoEmailService>();
    
    // Background Jobs
    services.AddHostedService<SecurityCleanupJob>();
    
    return services;
}
```

**Web Layer (DependencyInjection.cs)**:
```csharp
public static IServiceCollection AddWebServices(this IServiceCollection services)
{
    services.AddDatabaseDeveloperPageExceptionFilter();
    
    services.AddScoped<IUser, CurrentUser>();
    services.AddScoped<IHttpContextInfo, HttpContextInfo>();
    services.AddHttpContextAccessor();
    
    services.AddHealthChecks()
        .AddDbContextCheck<ApplicationDbContext>();
    
    services.AddExceptionHandler<CustomExceptionHandler>();
    
    services.AddEndpointsApiExplorer();
    services.AddOpenApiDocument(configure => { ... });
    
    services.AddCors(options => { ... });
    
    return services;
}
```

### 8.2 Lifetimes

| Lifetime | Uso | Ejemplos |
|----------|-----|----------|
| **Singleton** | Una instancia para toda la aplicación | TimeProvider, IAuthorizationHandler |
| **Scoped** | Una instancia por request HTTP | DbContext, IUser, Services |
| **Transient** | Nueva instancia cada vez | IIdentityService, Validators |

---

## 9. Manejo de Errores

### 9.1 Estrategia Global

```
Exception
    ↓
CustomExceptionHandler (IExceptionHandler)
    ↓
┌─────────────────────────────────────┐
│  ValidationException → 400          │
│  NotFoundException → 404            │
│  UnauthorizedAccessException → 401  │
│  ForbiddenAccessException → 403     │
│  Otras → 500 (no manejadas aquí)    │
└─────────────────────────────────────┘
    ↓
RFC 7807 ProblemDetails Response
```

### 9.2 CustomExceptionHandler

```csharp
public class CustomExceptionHandler : IExceptionHandler
{
    private readonly Dictionary<Type, Func<HttpContext, Exception, Task>> _exceptionHandlers;
    
    public CustomExceptionHandler()
    {
        _exceptionHandlers = new()
        {
            { typeof(ValidationException), HandleValidationException },
            { typeof(NotFoundException), HandleNotFoundException },
            { typeof(UnauthorizedAccessException), HandleUnauthorizedAccessException },
            { typeof(ForbiddenAccessException), HandleForbiddenAccessException },
        };
    }
    
    public async ValueTask<bool> TryHandleAsync(HttpContext httpContext, 
        Exception exception, CancellationToken cancellationToken)
    {
        var exceptionType = exception.GetType();
        
        if (_exceptionHandlers.ContainsKey(exceptionType))
        {
            await _exceptionHandlers[exceptionType].Invoke(httpContext, exception);
            return true;
        }
        
        return false;
    }
    
    private async Task HandleValidationException(HttpContext httpContext, Exception ex)
    {
        var exception = (ValidationException)ex;
        httpContext.Response.StatusCode = StatusCodes.Status400BadRequest;
        
        await httpContext.Response.WriteAsJsonAsync(new ValidationProblemDetails(exception.Errors)
        {
            Status = StatusCodes.Status400BadRequest,
            Type = "https://tools.ietf.org/html/rfc7231#section-6.5.1"
        });
    }
}
```

### 9.3 Excepciones Personalizadas

**ValidationException.cs**:
```csharp
public class ValidationException : Exception
{
    public IDictionary<string, string[]> Errors { get; }
    
    public ValidationException() : base("Uno o más errores de validación ocurrieron.")
    {
        Errors = new Dictionary<string, string[]>();
    }
    
    public ValidationException(IEnumerable<ValidationFailure> failures) : this()
    {
        Errors = failures
            .GroupBy(e => e.PropertyName, e => e.ErrorMessage)
            .ToDictionary(failureGroup => failureGroup.Key, failureGroup => failureGroup.ToArray());
    }
}
```

### 9.4 Códigos HTTP Implementados

| Código | Uso | Ejemplo |
|--------|-----|---------|
| **200 OK** | Consulta exitosa con datos | GET /roles |
| **201 Created** | Recurso creado | POST /roles |
| **204 No Content** | Operación exitosa sin datos | PUT /roles/{id}, DELETE /roles/{id} |
| **400 Bad Request** | Validación fallida | Datos inválidos |
| **401 Unauthorized** | No autenticado | Token inválido/expirado |
| **403 Forbidden** | Sin permisos | Usuario sin rol Administrator |
| **404 Not Found** | Recurso no existe | GET /roles/999 |
| **500 Internal Server Error** | Error no manejado | Excepción inesperada |



---

## 10. Testing

### 10.1 Estructura de Tests

```
tests/
├── Application.UnitTests/          # Tests unitarios de Application
│   ├── Common/
│   │   ├── Behaviours/
│   │   └── Exceptions/
│   └── Application.UnitTests.csproj
├── Application.FunctionalTests/    # Tests end-to-end
│   ├── BaseTestFixture.cs
│   ├── CustomWebApplicationFactory.cs
│   ├── ITestDatabase.cs
│   ├── SqlServerTestDatabase.cs
│   └── Application.FunctionalTests.csproj
├── Domain.UnitTests/               # Tests de lógica de dominio
│   ├── ValueObjects/
│   │   └── ColourTests.cs
│   └── Domain.UnitTests.csproj
└── Infrastructure.IntegrationTests/ # Tests de integración
    └── Infrastructure.IntegrationTests.csproj
```

### 10.2 Unit Tests

**Ejemplo: ColourTests.cs**
```csharp
[TestFixture]
public class ColourTests
{
    [Test]
    public void ShouldReturnCorrectColourCode()
    {
        var code = "#FFFFFF";
        var colour = Colour.From(code);
        
        colour.Code.Should().Be(code);
    }
    
    [Test]
    public void ToStringReturnsCode()
    {
        var colour = Colour.White;
        
        colour.ToString().Should().Be(colour.Code);
    }
    
    [Test]
    public void ShouldThrowUnsupportedColourException()
    {
        FluentActions.Invoking(() => Colour.From("InvalidColour"))
            .Should().Throw<UnsupportedColourException>();
    }
}
```

### 10.3 Functional Tests

**CustomWebApplicationFactory.cs**:
```csharp
public class CustomWebApplicationFactory : WebApplicationFactory<Program>
{
    private readonly ITestDatabase _testDatabase;
    
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remover DbContext real
            var descriptor = services.SingleOrDefault(d => 
                d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
            if (descriptor != null)
                services.Remove(descriptor);
            
            // Agregar DbContext de test
            services.AddDbContext<ApplicationDbContext>((sp, options) =>
            {
                options.UseSqlServer(_testDatabase.GetConnection());
            });
        });
    }
}
```

**BaseTestFixture.cs**:
```csharp
[TestFixture]
public abstract class BaseTestFixture
{
    private CustomWebApplicationFactory _factory = null!;
    private IServiceScopeFactory _scopeFactory = null!;
    
    [SetUp]
    public async Task TestSetUp()
    {
        _factory = new CustomWebApplicationFactory();
        _scopeFactory = _factory.Services.GetRequiredService<IServiceScopeFactory>();
        await ResetState();
    }
    
    [TearDown]
    public async Task TestTearDown()
    {
        await _factory.DisposeAsync();
    }
    
    public async Task<TResponse> SendAsync<TResponse>(IRequest<TResponse> request)
    {
        using var scope = _scopeFactory.CreateScope();
        var mediator = scope.ServiceProvider.GetRequiredService<ISender>();
        return await mediator.Send(request);
    }
    
    private async Task ResetState()
    {
        using var scope = _scopeFactory.CreateScope();
        var respawner = scope.ServiceProvider.GetRequiredService<Respawner>();
        await respawner.ResetAsync(_factory.GetConnection());
    }
}
```

### 10.4 Herramientas de Testing

| Herramienta | Propósito |
|-------------|-----------|
| **NUnit** | Framework de testing |
| **FluentAssertions** | Aserciones legibles |
| **Moq** | Mocking de dependencias |
| **Respawn** | Reset de base de datos entre tests |
| **WebApplicationFactory** | Testing de API end-to-end |

### 10.5 Ejecutar Tests

```bash
# Todos los tests
dotnet test

# Con cobertura
dotnet test /p:CollectCoverage=true /p:CoverageReportFormat=opencover

# Solo unitarios
dotnet test --filter "FullyQualifiedName~UnitTests"

# Solo funcionales
dotnet test --filter "FullyQualifiedName~FunctionalTests"

# Con verbosidad
dotnet test --verbosity detailed
```

---

## 11. Consideraciones de Producción

### 11.1 Configuración de Entornos

**appsettings.Production.json**:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=prod-server;Database=SAPFIAIDb;User Id=sa;Password=***;TrustServerCertificate=true"
  },
  "Jwt": {
    "Key": "*** USAR VARIABLE DE ENTORNO ***",
    "Issuer": "SAPFIAI-Production",
    "Audience": "SAPFIAI-Users",
    "ExpireMinutes": "15"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.AspNetCore": "Warning",
      "SAPFIAI": "Information"
    }
  },
  "Security": {
    "RefreshToken": {
      "ExpirationDays": 7,
      "MaxActiveTokensPerUser": 3
    },
    "RateLimiting": {
      "MaxAttemptsPerIp": 3,
      "WindowMinutes": 15
    },
    "AccountLock": {
      "MaxFailedAttempts": 3,
      "LockoutMinutes": 30
    }
  }
}
```

### 11.2 Variables de Entorno

**Archivo .env (NO commitear)**:
```bash
# Base de datos
ConnectionStrings__DefaultConnection="Server=...;Database=SAPFIAIDb;..."

# JWT (CRÍTICO - Usar secretos seguros)
Jwt__Key="TU_CLAVE_SUPER_SECRETA_DE_AL_MENOS_32_CARACTERES"
Jwt__Issuer="SAPFIAI-Production"
Jwt__Audience="SAPFIAI-Users"
Jwt__ExpireMinutes="15"

# Email (Brevo)
Brevo__ApiKey="xkeysib-..."
Brevo__SenderEmail="noreply@tudominio.com"
Brevo__SenderName="SAPFIAI"

# Seguridad
Security__RefreshToken__ExpirationDays="7"
Security__RateLimiting__MaxAttemptsPerIp="3"
Security__AccountLock__MaxFailedAttempts="3"
Security__BlackList__EnableAutoBlock="true"
```

### 11.3 Publicación

**Comando de publicación**:
```bash
dotnet publish src/Web/Web.csproj \
  -c Release \
  -o ./publish \
  --self-contained false \
  --runtime win-x64
```

**Archivos generados**:
```
publish/
├── appsettings.json
├── appsettings.Production.json
├── Web.dll
├── Web.exe
├── web.config
└── wwwroot/
```

### 11.4 Despliegue en IIS

**web.config**:
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <handlers>
        <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet" 
                  arguments=".\Web.dll" 
                  stdoutLogEnabled="true" 
                  stdoutLogFile=".\logs\stdout" 
                  hostingModel="inprocess">
        <environmentVariables>
          <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Production" />
        </environmentVariables>
      </aspNetCore>
    </system.webServer>
  </location>
</configuration>
```

### 11.5 Health Checks

**Configuración**:
```csharp
services.AddHealthChecks()
    .AddDbContextCheck<ApplicationDbContext>()
    .AddSqlServer(connectionString)
    .AddCheck("self", () => HealthCheckResult.Healthy());
```

**Endpoint**:
```
GET /health

Response:
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0234567",
  "entries": {
    "ApplicationDbContext": {
      "status": "Healthy",
      "duration": "00:00:00.0123456"
    },
    "sqlserver": {
      "status": "Healthy",
      "duration": "00:00:00.0098765"
    }
  }
}
```

### 11.6 Logging en Producción

**Configuración recomendada**:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information",
      "Microsoft.EntityFrameworkCore": "Warning",
      "SAPFIAI": "Information"
    }
  }
}
```

**Integración con Application Insights** (opcional):
```csharp
builder.Services.AddApplicationInsightsTelemetry(options =>
{
    options.ConnectionString = builder.Configuration["ApplicationInsights:ConnectionString"];
});
```

### 11.7 Performance

**Optimizaciones implementadas**:
- ✅ AsNoTracking() para queries de solo lectura
- ✅ Índices en columnas frecuentemente consultadas
- ✅ Paginación en listados grandes
- ✅ Caché de memoria para datos estáticos
- ✅ Compresión de respuestas HTTP
- ✅ Connection pooling de EF Core

**PerformanceBehaviour** - Monitoreo automático:
```csharp
if (elapsedMilliseconds > 500)
{
    _logger.LogWarning("Long Running Request: {Name} ({ElapsedMilliseconds}ms)", 
        requestName, elapsedMilliseconds);
}
```

### 11.8 Seguridad en Producción

**Checklist**:
- ✅ HTTPS obligatorio
- ✅ JWT con clave segura (>32 caracteres)
- ✅ Refresh tokens con rotación
- ✅ Rate limiting habilitado
- ✅ IP blocking activo
- ✅ CORS configurado correctamente
- ✅ Secrets en variables de entorno
- ✅ SQL Injection protegido (EF Core parametrizado)
- ✅ XSS protegido (validación de entrada)
- ✅ CSRF no aplica (API stateless)

**Headers de seguridad recomendados**:
```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    context.Response.Headers.Add("X-XSS-Protection", "1; mode=block");
    context.Response.Headers.Add("Referrer-Policy", "no-referrer");
    await next();
});
```

### 11.9 Monitoreo

**Métricas clave a monitorear**:
- Tiempo de respuesta de endpoints
- Tasa de errores (4xx, 5xx)
- Uso de CPU y memoria
- Conexiones a base de datos
- Intentos de login fallidos
- IPs bloqueadas
- Tokens generados/revocados

**Herramientas recomendadas**:
- Application Insights (Azure)
- Seq (logging estructurado)
- Prometheus + Grafana
- ELK Stack (Elasticsearch, Logstash, Kibana)

### 11.10 Backup y Recuperación

**Estrategia de backup**:
1. **Base de datos**: Backup diario completo + transaccional cada hora
2. **Archivos**: Backup de configuración y logs
3. **Secrets**: Almacenados en Azure Key Vault o similar

**Script de backup SQL Server**:
```sql
BACKUP DATABASE [SAPFIAIDb]
TO DISK = 'C:\Backups\SAPFIAIDb_Full.bak'
WITH FORMAT, INIT, COMPRESSION,
NAME = 'Full Backup of SAPFIAIDb';
```

---

### 12.0 Métricas de Calidad

| Métrica | Estado | Observación |
|---------|--------|-------------|
| Dependency Rule | ✅ 100% | Sin violaciones |
| SOLID Principles | ✅ 100% | Aplicados consistentemente |
| Code Coverage | ⚠️ Parcial | Expandir tests unitarios |
| Duplicación | ✅ Mínima | Código DRY |
| Complejidad Ciclomática | ✅ Baja | Métodos pequeños y enfocados |
| Documentación | ✅ Completa | README, docs técnicos, comentarios |



## 13. Referencias y Recursos

### 13.1 Documentación Oficial

- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [ASP.NET Core Documentation](https://learn.microsoft.com/en-us/aspnet/core/)
- [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)
- [MediatR](https://github.com/jbogard/MediatR)
- [FluentValidation](https://docs.fluentvalidation.net/)

### 13.2 Artículos Relevantes

- [CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)
- [Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
- [Unit of Work Pattern](https://martinfowler.com/eaaCatalog/unitOfWork.html)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)

### 13.3 Videos Recomendados

- [Clean Architecture with ASP.NET Core - Jason Taylor (GOTO 2019)](https://www.youtube.com/watch?v=dK4Yb6-LxAk)
- [SOLID Principles](https://www.youtube.com/watch?v=TMuno5RZNeE)
- [CQRS and Event Sourcing](https://www.youtube.com/watch?v=JHGkaShoyNs)

### 13.4 Libros

- "Clean Architecture" - Robert C. Martin
- "Domain-Driven Design" - Eric Evans
- "Patterns of Enterprise Application Architecture" - Martin Fowler
- "Implementing Domain-Driven Design" - Vaughn Vernon


