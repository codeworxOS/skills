---
name: codeworx-rest
license: MIT
description: Create, extend, or test Codeworx.Rest endpoints and generated clients. Use for RestRoute contracts, service implementations, ASP.NET Core hosting, proxy generation, serialization, and typed HTTP errors.
---

# Create or extend Codeworx.Rest services

Define the HTTP API on an interface in a contract library. Implement that interface in a service library. The implementation does not need a `Controller` suffix or a `ControllerBase` base class. Keep routing attributes on the contract and ASP.NET Core MVC dependencies in the host.

## When to use this skill

- Add or change an endpoint in a solution that uses Codeworx.Rest.
- Share a strongly typed interface so dependency injection can supply either a local implementation or an HTTP client proxy.

If the user explicitly requests a native ASP.NET Core controller, use MVC attributes directly instead.

## Attribute mapping

Import `Codeworx.Rest` for the following attributes. Apply the route prefix to the interface, HTTP verbs and responses to methods, and binding attributes to parameters.

| ASP.NET Core MVC | Codeworx.Rest |
| --- | --- |
| `[Route("api/sample")]` | `[RestRoute("api/sample")]` |
| `[HttpGet]` | `[RestGet]` |
| `[HttpPost]` | `[RestPost]` |
| `[HttpPut]` | `[RestPut]` |
| `[HttpDelete]` | `[RestDelete]` |
| `[HttpPatch]` | `[RestPatch]` |
| `[HttpHead]` | `[RestHead]` |
| `[HttpOptions]` | `[RestOptions]` |
| `[FromBody]` | `[BodyMember]` |
| `[FromQuery]` | `[QueryMember]` |
| `[Consumes("application/json")]` | `[BodyMember("application/json")]` on the body parameter |
| `[ProducesResponseType(...)]` | `[ResponseType(...)]` |

Use `[QueryMember]` to bind a parameter only from the query string, just like `[FromQuery]` in MVC. The Codeworx.Rest client can also expand a complex query parameter into key-value pairs using its public properties.

For authorization, import `Codeworx.Rest.Authorization`:

- `[Policy("PolicyName")]` corresponds to `[Authorize(Policy = "PolicyName")]`. Use a policy configured in the host.
- `[Anonymous]` corresponds to `[AllowAnonymous]`. Use it only when the endpoint should allow anonymous access.

## Workflow

### Step 1: Identify the endpoint

Check the existing solution, module, namespaces, and naming conventions. Identify the service and action, HTTP verb, route, parameter names and types, binding sources, response types, and authorization requirements.

**Preserve compatibility unless a breaking change is explicitly requested.** Check callers, implementations, generated proxies, and existing tests. Keep public signatures, routes, verbs, parameter names and binding sources, DTO fields, media types, status codes, and error payloads stable. Adding a parameter, even an optional `CancellationToken`, changes the interface. If a breaking change is necessary, agree on a migration or versioned endpoint first.

### Step 2: Find or create the contract project

Reuse the existing contract project and interface when possible. Otherwise, use `{Solution}.{Module}.Contract` and `I{Service}Service` unless the solution follows a different convention. Omit `.{Module}` for solutions without modules. Reference `Codeworx.Rest.Primitives` from the contract project.

### Step 3: Define the contract

Use `Task` for actions without a result and `Task<T>` for actions that return a value. Give each action one HTTP verb attribute. Match route placeholders to parameter names. The client sends remaining simple values in the query string unless marked `[BodyMember]`.

- For POST and PUT, prefer a single request DTO marked `[BodyMember]`. See [Request bodies and serialization](references/serialization.md) for optional bodies, streams, and formatters.
- For cancellable operations, use at most one `CancellationToken`, conventionally last and without binding attributes. The client passes it to `HttpClient.SendAsync` instead of serializing it. Forward the token received by the service to downstream operations.

For example, `GET /api/sample/1?includeDetails=true` binds `id` from the route and `includeDetails` from the query string. Keep the success and error models in the contract project.

```csharp
using System.Threading.Tasks;
using Codeworx.Rest;

namespace Sample.Contract;

public record ResultDto(int Id, string Details);
public record NotFoundError(int Id);

[RestRoute("api/sample")]
public interface ISampleService
{
    [RestGet("{id}")]
    [ResponseType(200, typeof(ResultDto))]
    [ResponseType(404, typeof(NotFoundError))]
    Task<ResultDto> GetResultAsync(int id, [QueryMember] bool includeDetails);
}
```

`[ResponseType]` describes a response. It does not set the HTTP status of a normal return value. A non-null result typically produces HTTP 200. Choose the overload that describes each response:

- `[ResponseType(200)]` specifies only the status code.
- `[ResponseType(404, typeof(NotFoundError))]` also specifies the payload type.
- `[ResponseType(200, typeof(Stream), "application/pdf")]` also specifies the media type for a stream response.

### Step 4: Find or create the service project

Reference the contract project from the service project. Follow the existing naming conventions or use `{Solution}.{Module}.Service` and `{Service}Service`. As with the contract project, omit `.{Module}` if it does not apply.

### Step 5: Implement the contract

Implement the interface with public methods. Keep the parameter names and types consistent with the contract. For a declared error, throw `ServiceException<TPayload>` with the matching payload. See [Typed errors](references/error-handling.md) for the server and client behavior.

```csharp
using System.Threading.Tasks;
using Codeworx.Rest;
using Sample.Contract;

namespace Sample.Service;

public class SampleService : ISampleService
{
    public Task<ResultDto> GetResultAsync(int id, bool includeDetails)
    {
        if (id != 1)
        {
            throw new ServiceException<NotFoundError>(new NotFoundError(id));
        }

        return Task.FromResult(new ResultDto(id, includeDetails ? "Sample details" : string.Empty));
    }
}
```

### Step 6: Connect the host and consumers

- **HTTP host:** Check `AddControllers().AddRestContract()` and `MapControllers()`. See [Host configuration](references/host-configuration.md) for discovery, model validation, authorization, and `[IgnoreApi]`.
- **Consumers:** Use the local implementation for in-process calls or regenerate the HTTP proxy after contract changes. See [Client generation and registration](references/client-generation.md) for the CLI, dependency injection, and service groups.

### Step 7: Verify the endpoint

- [ ] Run `dotnet build` from the solution directory and fix any errors introduced by the change.
- [ ] Run the relevant tests. Check both the HTTP response and the generated client's behavior using the [integration testing guide](references/integration-testing.md).
- [ ] Review contract and generated code changes for unintended differences. Keep existing consumer tests passing.
- [ ] Keep MVC packages such as `Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation` out of the contract and service libraries.

## Common pitfalls

- A contract method without a REST verb attribute is not exposed as an HTTP action.
- Do not mark a route parameter with `[QueryMember]` or `[BodyMember]`. The client rejects that combination.
- Use distinct status codes and payload types for an action's responses. The client looks up error types by status code, and the server looks up status codes by payload type.

## References

- [Codeworx.Rest source repository](https://github.com/codeworxOS/RestContract)
- [Create web APIs with ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/web-api/)