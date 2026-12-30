---
name: codeworx-authorization
description: Use the Codeworx.Authorization NuGet packages to add right-based authorization to an ASP.NET Core application, or the @codewx/authorization npm packages in React/Angular frontends. Use when defining rights/right sets, wiring up EF Core right storage and sync, implementing IAuthorizationUserInformation, registering the DI services, protecting controllers or Codeworx.Rest contracts with operation permissions, checking rights programmatically, setting up remote right validation in a microservice landscape, or validating rights from a TypeScript frontend (React hooks / Angular directive, custom validation providers, configurable service targets).
---

# Using Codeworx.Authorization in an application

Right-based authorization for ASP.NET Core: rights are integer keys grouped into right sets, which are assigned to right holders (users, groups). The current user's holder assignments are resolved via `IAuthorizationUserInformation` and validated against required rights, with distributed caching built in.

## Which packages to install

The current release supports .NET 10 and 11 and EF Core 10 and 11 only.

| Package | When you need it |
|---|---|
| `Codeworx.Authorization.AspNetCore` | For plain ASP.NET Core MVC apps — enforces `[AuthorizeOperationPermission]` on controllers via `AddOperationPermissionHandler()`. |
| `Codeworx.Authorization.AspNetCore.Rest` | Additionally, when using Codeworx.Rest contracts — `AddOperationPermissionRestSupport()` maps `[OperationPermission]` on contract interfaces and methods to authorization requirements. |
| `Codeworx.Authorization.EntityFrameworkCore` | When storing rights/right sets/assignments in your own EF Core `DbContext`. Match the package major to your `Microsoft.EntityFrameworkCore` major (10 or 11). |
| `Codeworx.Authorization.Service` | Base class `SimpleRightValidationService<TRightHolder>` for checking EF Core assignments. Versioned with `Codeworx.Authorization`, not EF Core. |
| `Codeworx.Authorization` | Core `PermissionValidator` — comes transitively; reference directly when using `IPermissionValidator` outside ASP.NET Core. |
| `Codeworx.Authorization.Primitives` | Abstractions only — for shared contracts/libraries that shouldn't take the full dependency. |
| `Codeworx.Authorization.Contract` | The Codeworx.Rest contract `ISimpleRightValidationService` — reference when calling a remote validation service from another service. |

## Setup walkthrough

### 1. Define your rights

Rights are `public const int` fields on a container class. `[DefaultRightSet]` declares which right sets a right belongs to by default (repeatable, on class and fields; nested public classes are picked up too):

```csharp
[DefaultRightSet("Admin")] // class-level set contains ALL rights of the container
public class SampleRights
{
    [DefaultRightSet("Reader", "Writer")]
    public const int Read = 1;

    [DefaultRightSet("Writer")]
    public const int Write = 2;

    public const int Delete = 3; // Admin via class level only
}
```

A class-level `[DefaultRightSet]` applies to every right in the container, so it is effectively an all-rights/admin set — don't repeat it on individual fields.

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
- `ValidUntil` — a future timestamp (e.g. token expiry) sets the cache expiration. A missing or past value falls back to 5 minutes.

### 6. Register services

```csharp
services.AddHttpContextAccessor();               // required by the authorization handler
services.AddAuthorization();
services.AddDistributedMemoryCache();            // or any real IDistributedCache
services.AddCodeworxAuthorization();             // IPermissionValidator + SimpleRightValidationProvider
services.AddOperationPermissionHandler();        // ASP.NET Core enforcement ([AuthorizeOperationPermission])
services.AddScoped<IAuthorizationUserInformation, MyUserInformation>();

services.AddDbContext<MyDbContext>(...);
services.AddScoped<ISimpleRightValidationService, MyRightValidationService>();
```

For Codeworx.Rest contracts, also enable contract discovery on the MVC builder and register the permission metadata provider:

```csharp
services.AddControllers().AddRestContract(true);
services.AddOperationPermissionRestSupport();
```

The validation service derives from the package base class:

```csharp
public class MyRightValidationService : SimpleRightValidationService<RightHolder>
{
    public MyRightValidationService(IAuthorizationUserInformation user, MyDbContext context)
        : base(user, context) { }
}
```

As in `PlaywrightRightValidationService`, DI resolves the concrete context and the subclass passes it to the base constructor. Only add `services.AddScoped<DbContext>(sp => sp.GetRequiredService<MyDbContext>());` if a constructor resolved by DI requests `DbContext` directly.

### 7. Protect endpoints

On MVC controllers, use `[AuthorizeOperationPermission]` (an `AuthorizeAttribute`; when multiple rights are given, **all** are required):

```csharp
[HttpGet("write")]
[AuthorizeOperationPermission(SampleRights.Write)]
public IActionResult Write() => Ok();
```

Use `[OperationPermission(SampleRights.Write)]` only on Codeworx.Rest contract interfaces or their methods, not on MVC controller classes. The registered `IAttributeMetadataProvider` maps it to the requirement.

### 8. Check rights programmatically

Inject `IPermissionValidator` anywhere:

```csharp
bool canWrite = await validator.HasRightAsync(SampleRights.Write);
bool[] results = await validator.HasRightsAsync(SampleRights.Read, SampleRights.Write);
```

For background jobs/automation that must bypass right checks, call `IPermissionValidator.EnableAutomationContext()` once in that execution flow (sets an `AsyncLocal` flag; `HasRightAsync`/`HasRightsAsync` then return `true`).

## Behavior to be aware of

- **Caching**: results are cached in `IDistributedCache` per user (`{user.Key}_{right}`) until a future `ValidUntil` or for 5 minutes if it is missing or past. Changed assignments take effect after cache expiry — use a shared distributed cache (not in-memory) when running multiple instances.
- **Registration**: `AddOrReplace` deduplicates exact service/implementation pairs. Registering a different implementation leaves the original registered. Remove the original explicitly if you need to replace it.
- **Unauthenticated users** fail every check without hitting providers or the database.
- **Multiple rights** on one attribute are AND-combined.
- **Remote validation**: `ISimpleRightValidationService` is a Codeworx.Rest contract (`POST api/authorization/simpleright`). A service owning the rights database can expose it; other services register a generated Rest client as `ISimpleRightValidationService` and reuse `AddCodeworxAuthorization()` unchanged — `SimpleRightValidationProvider` calls whatever is in DI.
- **EF Core alignment**: only `Codeworx.Authorization.EntityFrameworkCore` tracks the EF Core major (10 or 11). `Codeworx.Authorization.Service` follows the core package.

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

Add a migration afterwards. Use `SimpleRightSetAssignment` for global rights and the new entity for tenant-scoped ones.

**Keep global checks separate.** `SimpleRightValidationService<RightHolder>` queries `RightSetAssignment<RightHolder>`, which includes tenant assignments without filtering by tenant. When using both types, register your own `ISimpleRightValidationService` instead of the unmodified base service. Start its global query with `db.Set<SimpleRightSetAssignment<RightHolder>>()` so a tenant grant cannot satisfy `HasRightAsync`. Use `HasTenantRightAsync` for tenant checks, including grants with a `null` tenant.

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
    private readonly MyDbContext _db;

    public TenantRightValidationService(IAuthorizationUserInformation user, MyDbContext db)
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

# Frontend (TypeScript / React / Angular)

The Nx workspace under `frontend/` in the source repo ships three npm packages (scope `@codewx`) that bring the same provider-based validation model to the browser. **User context stays in the backend** — the client only posts validation items to configurable service targets; results are cached client-side.

| Package | Purpose | Versioning |
|---|---|---|
| `@codewx/authorization` | Framework-agnostic `PermissionValidator`, `ValidationItem`, abstract `ValidationProvider`, `SimpleRightValidationProvider` (calls `ISimpleRightValidationService`), `PermissionCache`, `hasRight`/`hasRights` helpers | Aligned with the NuGet `Codeworx.Authorization` version |
| `@codewx/authorization-react` | React bindings: `AuthorizationProvider`, hooks, `<RequirePermission>` | major.minor follows the supported React version, hotfix follows the core package |
| `@codewx/authorization-angular` | Angular bindings: DI setup + `*cwHasPermission` directive | major.minor follows the supported Angular version, hotfix follows the core package |

Prereleases are published under the `next` dist-tag (`npm i @codewx/authorization@next`).

## Registration

### Angular

```ts
import { provideHttpClient } from '@angular/common/http';
import type { ApplicationConfig } from '@angular/core';
import { provideCodeworxAuthorization, provideSimpleRightValidation } from '@codewx/authorization-angular';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(),                    // required — validation goes through HttpClient (interceptors apply)
    provideCodeworxAuthorization(),         // PermissionValidator in DI; options: { cache?, options? }
    provideSimpleRightValidation(),         // default target: api/authorization/simpleright
    // provideSimpleRightValidation('https://api.example.com/rights'),
  ],
};
```

### React

```tsx
import { AuthorizationProvider } from '@codewx/authorization-react';
import { SimpleRightValidationProvider } from '@codewx/authorization';

// zero-config: defaults to SimpleRightValidationProvider on api/authorization/simpleright
<AuthorizationProvider>
  <App />
</AuthorizationProvider>

// or configured
<AuthorizationProvider
  providers={[new SimpleRightValidationProvider({ serviceUrl: 'https://api.example.com/rights' })]}
>
  <App />
</AuthorizationProvider>
```

## Usage

### Angular

```ts
import { Component } from '@angular/core';
import { RightValidationItem } from '@codewx/authorization';
import { HasPermissionDirective } from '@codewx/authorization-angular';

@Component({
  imports: [HasPermissionDirective],
  template: `
    <button *cwHasPermission="2">Write</button>          <!-- plain right key -->
    <button *cwHasPermission="deleteItem">Delete</button> <!-- ValidationItem -->
  `,
})
export class SampleComponent {
  deleteItem = new RightValidationItem(3);
}
```

Imperative checks use the shared helpers with the injected validator:

```ts
import { inject, Injectable } from '@angular/core';
import { hasRight, hasRights, PermissionValidator } from '@codewx/authorization';

@Injectable({ providedIn: 'root' })
export class PermissionChecks {
  private readonly validator = inject(PermissionValidator);

  async canWrite() {
    return await hasRight(this.validator, 2);
  }

  async permissions() {
    const [read, write] = await hasRights(this.validator, 1, 2);
    return { read, write };
  }
}
```

### React

```tsx
import { RequirePermission, useHasRight, useRights } from '@codewx/authorization-react';

export function Toolbar() {
  const canDelete = useHasRight(3);                    // single right
  const { results, loading } = useRights(1, 2);        // multiple rights

  return (
    <>
      <RequirePermission item={2} fallback={<span>Read-only</span>}>
        <button>Write</button>
      </RequirePermission>
      {canDelete && <button>Delete</button>}
    </>
  );
}
```

`hasRight`/`hasRights` (and their hook equivalents) honor the automation context: after `enableAutomationContext()` they return `true` without calling the backend.

## Extending with context-specific validation (frontend)

Mirrors the .NET pipeline: one `ValidationItem` subclass + one `ValidationProvider` subclass per context. Example: project-scoped rights against `api/authorization/projectright`. Put the item and provider in `project-rights.ts`.

### 1. ValidationItem — context goes into the cache key

```ts
import { ValidationItem, ValidationProvider, ValidationResponse, fetchTransport, type HttpTransport } from '@codewx/authorization';

export class ProjectRightValidationItem extends ValidationItem {
  public constructor(right: number, public readonly projectId: string) {
    super(right);
  }

  public getCacheKey(): string {
    return `project_${this.projectId}_right_${this.right}`;
  }
}
```

### 2. Provider — extend the abstract base class

`ValidationProvider` is an abstract class; cache (de)serialization defaults to JSON for plain `ValidationResponse` objects — override only for richer responses. Only `canHandle` and `validate` are required:

```ts
export class ProjectRightValidationProvider extends ValidationProvider {
  public constructor(
    private readonly serviceUrl = 'api/authorization/projectright',
    private readonly transport: HttpTransport = fetchTransport,  // injectable for framework HTTP pipelines
  ) {
    super();
  }

  public canHandle(item: ValidationItem): boolean {
    return item instanceof ProjectRightValidationItem;
  }

  public async validate(items: ValidationItem[]): Promise<ValidationResponse[]> {
    const requests = items.map((i) => ({
      right: i.right,
      projectId: (i as ProjectRightValidationItem).projectId,
    }));
    const result = (await this.transport(this.serviceUrl, requests)) as ({ hasPermission?: boolean } | null)[];
    return items.map((_, i) => new ValidationResponse(result?.[i]?.hasPermission ?? false));
  }
}
```

### 3. Register

Angular — add `projectRightProvider` to `appConfig.providers` alongside the simple provider. Use the `VALIDATION_PROVIDERS` multi token and `HttpClient` so interceptors apply:

```ts
import { HttpClient } from '@angular/common/http';
import { VALIDATION_PROVIDERS } from '@codewx/authorization-angular';
import { firstValueFrom } from 'rxjs';
import { ProjectRightValidationProvider } from './project-rights';

export const projectRightProvider = {
  provide: VALIDATION_PROVIDERS,
  multi: true,
  useFactory: (http: HttpClient) =>
    new ProjectRightValidationProvider(
      'api/authorization/projectright',
      (url, body) => firstValueFrom(http.post(url, body)),
    ),
  deps: [HttpClient],
};
```

React:

```tsx
<AuthorizationProvider
  providers={[
    new SimpleRightValidationProvider(),
    new ProjectRightValidationProvider('api/authorization/projectright'),
  ]}
>
```

### 4. Convenience helpers (optional)

```ts
export async function hasProjectRight(validator: PermissionValidator, projectId: string, right: number) {
  if (isAutomation()) return true;
  const [r] = await validator.hasPermission([new ProjectRightValidationItem(right, projectId)]);
  return r.hasPermission;
}

// React hook
export function useHasProjectRight(projectId: string, right: number): boolean {
  const validator = usePermissionValidator();
  const [has, setHas] = useState(false);
  useEffect(() => {
    hasProjectRight(validator, projectId, right).then(setHas);
  }, [validator, projectId, right]);
  return has;
}
```

In Angular, construct the item in the component, not in the template. A computed signal keeps it in sync with the project input:

```ts
import { Component, computed, input } from '@angular/core';
import { HasPermissionDirective } from '@codewx/authorization-angular';
import { ProjectRightValidationItem } from './project-rights';

@Component({
  selector: 'app-project-toolbar',
  imports: [HasPermissionDirective],
  template: `<button *cwHasPermission="writeItem()">Write</button>`,
})
export class ProjectToolbarComponent {
  readonly projectId = input.required<string>();
  readonly writeItem = computed(() => new ProjectRightValidationItem(2, this.projectId()));
}
```

In React, use `useHasProjectRight(projectId, 2)`.

### Notes

- The `PermissionValidator` routes each item to providers via `canHandle` and caches per `getCacheKey()` — include **every** context dimension in the cache key, otherwise results leak across tenants/projects.
- Cache defaults to `InMemoryPermissionCache`; inject your own `PermissionCache` (sessionStorage, IndexedDB, ...) via `provideCodeworxAuthorization({ cache })` / `<AuthorizationProvider cache={...}>`. On logout or user switch, run `await cache.clear()` before checking permissions for the next user.
- The `HttpTransport` abstraction keeps the core framework-free; the Angular helper wires `HttpClient`, everything else defaults to `fetch`.


# Testing frontend permission flows end to end

The source repo contains a complete Playwright e2e setup (`frontend/apps/*-sample` + `test/Codeworx.Authorization.PlaywrightHost`) worth copying when testing UI permission checks:

- **Test host**: a minimal ASP.NET Core app hosting `ISimpleRightValidationService` via Codeworx.Rest.AspNetCore. Points that matter:
  - **In-memory SQLite with shared cache** (`DataSource=<name>;Mode=Memory;Cache=Shared`) plus one anchor connection held open — a single shared `SqliteConnection` fails under concurrent browser traffic.
  - **Basic authentication** simulates users: the auth handler resolves the user's holder ids (user + direct/nested group ids) **async, once per request**, and stamps them onto the principal as claims. `IAuthorizationUserInformation` then only reads claims — never make sync DB queries or sync HTTP calls in user-information implementations.
  - **Groups can nest**: model the membership navigation on the `RightHolder` base (`Group.Members` is `ICollection<RightHolder>`) and resolve memberships breadth-first with a visited set (cycle protection). Assign right sets to groups; members inherit them transitively.
  - **`/health` endpoint performs a real validation round trip** (self-POST to the validation endpoint) so Playwright's webServer wait only passes once the whole pipeline (MVC, formatters, EF model) is hot — this avoids flaky first-request failures.
- **Playwright config**: each sample app's `playwright.config.mts` declares both the backend (`dotnet run ... --urls http://localhost:5099`, wait on `/health`) and the dev server as `webServer` entries. **Kill stale servers before rerunning** — `reuseExistingServer: true` will happily reuse an outdated backend.
- **Frontend**: simulate users by switching the `Authorization` header (React: rebuild the provider's transport per user; Angular: an HttpInterceptor reads a `UserContext` signal, and the shared `PERMISSION_CACHE` is cleared on user switch so cached results don't leak across identities).

Run with `npx nx e2e react-sample` / `npx nx e2e angular-sample`, or interactively via `npx playwright test --ui` in the sample app directory.
