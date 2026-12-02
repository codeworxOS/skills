---
name: codeworx-authrorization
description: Use the Codeworx.Authorization NuGet packages to add right-based authorization to an ASP.NET Core application. Use when defining rights/right sets, wiring up EF Core right storage and sync, implementing IAuthorizationUserInformation, registering the DI services, protecting controllers or Codeworx.Rest contracts with operation permissions, checking rights programmatically, or setting up remote right validation in a microservice landscape.
---

# Using Codeworx.Authorization in an application

Right-based authorization for ASP.NET Core: rights are integer keys grouped into right sets, which are assigned to right holders (users, groups). The current user's holder assignments are resolved via `IAuthorizationUserInformation` and validated against required rights, with distributed caching built in.

## Which packages to install

| Package | When you need it |
|---|---|
| `Codeworx.Authorization.AspNetCore` | For plain ASP.NET Core MVC apps — enforces `[OperationPermissionRequirement]` on controllers via `AddOperationPermissionHandler()`. |
| `Codeworx.Authorization.AspNetCore.Rest` | Additionally, when using Codeworx.Rest contracts — registers the metadata provider that maps `[OperationPermission]` on contracts/controllers to authorization requirements via `AddOperationPermissionRestSupport()`. |
| `Codeworx.Authorization.EntityFrameworkCore` | When storing rights/right sets/assignments in your own EF Core `DbContext`. **Package major version matches your EF Core major (8/9/10)** — install the version aligned with the `Microsoft.EntityFrameworkCore` version your app uses. |
| `Codeworx.Authorization.Service` | Base class `SimpleRightValidationService<TRightHolder>` for the validation service that checks rights against EF Core assignments. |
| `Codeworx.Authorization` | Core `PermissionValidator` — comes transitively; reference directly when using `IPermissionValidator` outside ASP.NET Core. |
| `Codeworx.Authorization.Primitives` | Abstractions only — for shared contracts/libraries that shouldn't take the full dependency. |
| `Codeworx.Authorization.Contract` | The Codeworx.Rest contract `ISimpleRightValidationService` — reference when calling a remote validation service from another service. |

## Setup walkthrough

### 1. Define your rights

Rights are `public const int` fields on a container class. `[DefaultRightSet]` declares which right sets a right belongs to by default (repeatable, on class and fields; nested public classes are picked up too):

```csharp
[DefaultRightSet("Everyone")]
public class SampleRights
{
    [DefaultRightSet("Reader", "Writer", "Admin")]
    public const int Read = 1;

    [DefaultRightSet("Writer", "Admin")]
    public const int Write = 2;

    [DefaultRightSet("Admin")]
    public const int Delete = 3;
}
```

Right keys must be unique integers across all containers you sync — they are the database identity of a right. Stored labels are `{ContainerName}_{FieldName}`. Optionally mark a container with `[RightUsage(AuthorizationConstants.RightUsage.Simple)]` (1 is the default).

### 2. Prepare your DbContext

In `OnModelCreating`, apply the authorization configuration with your right-holder entity type (the entity users/groups derive from — e.g. a `RightHolder` base with a discriminator):

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // ... your RightHolder/User/Group entity configuration ...
    modelBuilder.ApplyAuthorizationConfiguration<RightHolder>();
}
```

This adds `Right`, `RightSet`, `RightSetRight`, and `RightSetAssignment<TRightHolder>` to the model. `RightSetAssignment<TRightHolder>` is abstract — use the included `SimpleRightSetAssignment<TRightHolder>` or derive your own. Create a migration after adding this.

### 3. Sync rights into the database

Run at startup or seeding time (idempotent; removes rights that no longer exist in code and updates system-generated right sets — manually created right sets are untouched):

```csharp
await context.AddRightContainer<SampleRights>().SyncAsync();
```

### 4. Assign right sets to holders

Create assignments linking a holder (user or group id) to a right set:

```csharp
db.Set<SimpleRightSetAssignment<RightHolder>>().Add(
    new SimpleRightSetAssignment<RightHolder>
    {
        Id = Guid.NewGuid(),
        RightHolderId = userId,
        RightSetId = readerSet.Id,
    });
await db.SaveChangesAsync();
```

The sync also maintains a built-in "all rights" set (`AuthorizationConstants.RightSetAllId`) containing every known right — handy for an admin assignment.

### 5. Implement IAuthorizationUserInformation

Provide the current user's identity for validation — typically scoped per request, resolved from the authenticated principal:

- `RightHolderIds` — all holder ids of the user: their own id **plus** their group ids.
- `Key` — unique per user/session; it prefixes the cache key.
- `IsAuthenticated` — unauthenticated requests fail every check.
- `ValidUntil` — optional; caps how long validation results are cached (e.g. token expiry). Default cache lifetime is 5 minutes.

### 6. Register services

```csharp
services.AddHttpContextAccessor();               // required by the authorization handler
services.AddAuthorization();
services.AddDistributedMemoryCache();            // or any real IDistributedCache
services.AddCodeworxAuthorization();             // IPermissionValidator + SimpleRightValidationProvider
services.AddOperationPermissionHandler();        // ASP.NET Core enforcement ([OperationPermissionRequirement])
services.AddOperationPermissionRestSupport();    // additionally for Codeworx.Rest ([OperationPermission])
services.AddScoped<IAuthorizationUserInformation, MyUserInformation>();

services.AddDbContext<MyDbContext>(...);
services.AddScoped<DbContext>(sp => sp.GetRequiredService<MyDbContext>()); // required!
services.AddScoped<ISimpleRightValidationService, MyRightValidationService>();
```

The validation service derives from the package base class:

```csharp
public class MyRightValidationService : SimpleRightValidationService<RightHolder>
{
    public MyRightValidationService(IAuthorizationUserInformation user, DbContext context)
        : base(user, context) { }
}
```

Note: `SimpleRightValidationService<TRightHolder>` injects the **base** `DbContext`, so the base-type registration above is mandatory.

### 7. Protect endpoints

On MVC controllers, use `[OperationPermissionRequirement]` (an `AuthorizeAttribute`; when multiple rights are given, **all** are required):

```csharp
[HttpGet("write")]
[OperationPermissionRequirement(SampleRights.Write)]
public IActionResult Write() => Ok();
```

On Codeworx.Rest contracts, annotate the interface or methods with `[OperationPermission(SampleRights.Write)]` — the registered `IAttributeMetadataProvider` maps it to the requirement.

### 8. Check rights programmatically

Inject `IPermissionValidator` anywhere:

```csharp
bool canWrite = await validator.HasRightAsync(SampleRights.Write);
bool[] results = await validator.HasRightsAsync(SampleRights.Read, SampleRights.Write);
```

For background jobs/automation that must bypass right checks, call `IPermissionValidator.EnableAutomationContext()` once in that execution flow (sets an `AsyncLocal` flag; `HasRightAsync`/`HasRightsAsync` then return `true`).

## Behavior to be aware of

- **Caching**: results are cached in `IDistributedCache` per user (`{user.Key}_{right}`) for up to `ValidUntil`, otherwise 5 minutes. Changed assignments take effect after cache expiry — use a shared distributed cache (not in-memory) when running multiple instances.
- **Idempotent registration**: all package defaults are registered with an AddOrReplace pattern, so calling the `Add*` extensions more than once never stacks duplicates, and you can override a default (e.g. your own `IPermissionValidator`) by re-registering the same service/implementation pair.
- **Unauthenticated users** fail every check without hitting providers or the database.
- **Multiple rights** on one attribute are AND-combined.
- **Remote validation**: `ISimpleRightValidationService` is a Codeworx.Rest contract (`POST api/authorization/simpleright`). A service owning the rights database can expose it; other services register a generated Rest client as `ISimpleRightValidationService` and reuse `AddCodeworxAuthorization()` unchanged — `SimpleRightValidationProvider` calls whatever is in DI.
- **EF Core alignment**: always match `Codeworx.Authorization.EntityFrameworkCore` (and `Service`) package major to your EF Core major (8.x package ↔ EF Core 8, etc.).

## Extending with context-specific assignments (e.g. tenants)

The built-in `SimpleRightSetAssignment<TRightHolder>` grants a right set to a holder globally. To make assignments context-dependent (tenant, department, customer, ...), extend four layers: entity, DbContext configuration, validation pipeline (item/provider/contract/service), and a convenience extension method. The pattern below adds a nullable `TenantId` — `null` means the assignment applies to **all** tenants.

### 1. Derive an assignment entity

```csharp
public class TenantRightSetAssignment : RightSetAssignment<RightHolder>
{
    public Guid? TenantId { get; set; }
}
```

### 2. Configure the DbContext

Assignments use a TPH discriminator (byte column `Type`, defined by `ApplyAuthorizationConfiguration`). `SimpleRightSetAssignment` takes value `1` (`AuthorizationConstants.RightUsage.Simple`) — pick your own constant for each custom type:

```csharp
public const byte TenantRightUsage = 2;

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyAuthorizationConfiguration<RightHolder>();

    modelBuilder.Entity<TenantRightSetAssignment>(builder =>
    {
        builder.HasDiscriminator<byte>("Type").HasValue(TenantRightUsage);
    });
}
```

Add a migration afterwards. Keep the built-in `SimpleRightSetAssignment` for global rights and use the new entity for tenant-scoped ones.

### 3. Validation pipeline

**ValidationItem** — carry the context into the item and into the cache key so results are cached per user **and** tenant:

```csharp
public class TenantRightValidationItem : ValidationItem
{
    public TenantRightValidationItem(int right, Guid tenantId)
        : base(right)
    {
        TenantId = tenantId;
    }

    public Guid TenantId { get; }

    public override string GetCacheKey() => $"{Right}_{TenantId}";
}
```

**Contract** (Codeworx.Rest) — the provider talks to this service, whether it is local or remote:

```csharp
public class TenantRightRequest
{
    public int Right { get; set; }

    public Guid TenantId { get; set; }
}

[RestRoute("api/authorization/tenantright")]
public interface ITenantRightValidationService
{
    [RestPost]
    Task<ValidationResponse[]> GetValidationAsync([BodyMember] TenantRightRequest[] requests);
}
```

**Service** — grants the right when the holder has an assignment whose `TenantId` is either the requested tenant or `null` (all tenants):

```csharp
public class TenantRightValidationService : ITenantRightValidationService
{
    private readonly IAuthorizationUserInformation _user;
    private readonly DbContext _db;

    public TenantRightValidationService(IAuthorizationUserInformation user, DbContext db)
    {
        _user = user;
        _db = db;
    }

    public async Task<ValidationResponse[]> GetValidationAsync(TenantRightRequest[] requests)
    {
        var holderIds = _user.RightHolderIds.ToList();
        var rights = requests.Select(r => r.Right).ToArray();

        var assigned = await _db.Set<TenantRightSetAssignment>()
            .Where(a => holderIds.Contains(a.RightHolderId))
            .SelectMany(a => a.RightSet!.Rights.Select(r => new
            {
                RightKey = r.Right!.RightKey,
                a.TenantId,
            }))
            .Where(x => rights.Contains(x.RightKey))
            .ToListAsync();

        return requests
            .Select(req => new ValidationResponse(
                assigned.Any(x => x.RightKey == req.Right &&
                                  (x.TenantId == null || x.TenantId == req.TenantId))))
            .ToArray();
    }
}
```

**ValidationProvider** — derive from `ValidationProvider<TItem, TValidationResult>`; `CanHandle`, batching, and JSON cache serialization come for free:

```csharp
public class TenantRightValidationProvider : ValidationProvider<TenantRightValidationItem, ValidationResponse>
{
    private readonly ITenantRightValidationService _service;

    public TenantRightValidationProvider(ITenantRightValidationService service)
    {
        _service = service;
    }

    protected override async Task<ValidationResponse[]> ProcessAsync(TenantRightValidationItem[] items, CancellationToken token = default)
    {
        var requests = items.Select(i => new TenantRightRequest { Right = i.Right, TenantId = i.TenantId }).ToArray();
        var result = await _service.GetValidationAsync(requests);
        token.ThrowIfCancellationRequested();
        return result;
    }
}
```

Register both next to the standard setup — `PermissionValidator` picks up every `IValidationProvider` automatically:

```csharp
services.AddTransient<IValidationProvider, TenantRightValidationProvider>();
services.AddScoped<ITenantRightValidationService, TenantRightValidationService>();
```

### 4. Convenience extension method

Mirror the built-in `HasRightAsync`, including the automation bypass:

```csharp
public static async Task<bool> HasTenantRightAsync(this IPermissionValidator validator, Guid tenantId, int right)
{
    if (IPermissionValidator.IsAutomation)
    {
        return true;
    }

    var response = await validator.HasPermissionAsync([new TenantRightValidationItem(right, tenantId)]);
    return response[0].HasPermission;
}
```

Usage: `await validator.HasTenantRightAsync(currentTenantId, SampleTenantRights.UserRead);`

### Notes

- Context-specific `ValidationItem`s flow through the same `IPermissionValidator` and share its caching — the cache key must include every context dimension (`GetCacheKey()`), otherwise results leak across tenants.
- `ValidationItem` subclasses also work on `[OperationPermission]`-style attributes: create a requirement attribute carrying the tenant id and an `IAuthorizationHandler` that resolves the current tenant and calls `HasTenantRightAsync`.
- The same pattern covers any extra dimension (department, customer, region) — one assignment entity + one validation chain per dimension.

## Reference implementation

The repository's test project (`test/Codeworx.Authorization.Test` in the source repo) is a complete working example: `TestServerFactory` shows full DI wiring and seeding, `TestDbContext` the model configuration, `TestUserInformation` a user-info implementation, and `TestSimpleRightValidationService` the service subclass.

