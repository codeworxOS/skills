# Configure the ASP.NET Core host

Reference `Codeworx.Rest.AspNetCore` and the service project from the host. Extend the existing MVC registration rather than adding a second configuration. For a new minimal host using the sample service:

```csharp
using Sample.Service;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers()
    .AddApplicationPart(typeof(SampleService).Assembly)
    .AddRestContract();

var app = builder.Build();
app.MapControllers();
app.Run();
```

Add the application part explicitly only if MVC does not already discover the assembly. If a request returns an unexpected 404, check that the implementation is concrete, implements the `[RestRoute]` interface, and exposes a public method matching the contract. An interface method without a REST verb is not an action.

## Model validation

`AddRestContract()` does not opt into automatic model-state validation. Use `.AddRestContract(validateModelState: true)` **instead** when invalid input should short-circuit before the action runs. This adds an MVC convention; check existing host-wide validation settings before changing it.

For example, send `?id=invalid` to an action taking `[QueryMember] Guid id`. Expect HTTP 400 with the default invalid-model-state response. Test missing values, nullable values, and empty bodies separately. The validation response is not automatically a `ServiceException<TPayload>`; verify its actual schema before declaring a typed 400.

## Authorization and API visibility

Use `Codeworx.Rest.Authorization` for `[Policy]` and `[Anonymous]`. Register the named policy and the host's authentication scheme. Keep authentication before authorization in the request pipeline. Only exempt an action when anonymous access is intended.

```csharp
[RestRoute("api/operations")]
[Policy("Operations")]
public interface IOperationsService
{
    [RestGet("diagnostics")]
    [IgnoreApi]
    Task<string> GetDiagnosticsAsync();
}
```

`[IgnoreApi]` is in `Codeworx.Rest`. Apply it to a method or contract interface to hide that action or controller from MVC API Explorer and OpenAPI documents generated from it. **The route remains callable.** It does not enforce authorization or exclude a contract from proxy generation. Verify the published document and the endpoint's access policy independently.
