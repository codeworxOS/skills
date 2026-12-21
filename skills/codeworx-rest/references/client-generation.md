# Generate and register client proxies

Use an HTTP proxy when a consumer calls a remote service. For an in-process implementation, register `services.AddScoped<ISampleService, SampleService>()` instead. Inject `ISampleService` into callers in either case. Avoid registering both implementations for the same interface in one container unless the application deliberately selects between them.

## Generate the client

1. Look for an existing tool manifest, script, or build target. Prefer the repository's generation command and pinned version of `Codeworx.Rest.Tool.Cli`.
2. The target project must reference `Codeworx.Rest.Client` and the contract project. The generator reads project source, not just a compiled contract assembly.
3. For a local tool manifest containing `dotnet-restcontract`, run the following from the solution root, adjusting the names and paths:

```powershell
dotnet tool restore
dotnet restcontract --target .\src\Sample.Client\Sample.Client.csproj --source-projects Sample.Contract --output-dir Generated
```

`--target` takes a project **path**. If omitted, the current directory must contain exactly one `.csproj`. `--source-projects` takes project **names** visible to the target; omitting it scans only the target itself. `--output-dir` is relative to the target project and defaults to `generated`.

Check the reported interface count. For `[RestRoute]` on `ISampleService`, expect `SampleServiceClient.cs` and an assembly-level `RestProxy` mapping. If no interfaces match, verify the project reference, project name, and attribute on the interface. Regenerate after contract changes instead of editing generated files. Check for stale proxies after renames or removals.

## Register remote services

Import `Microsoft.Extensions.DependencyInjection` and the generated namespace. Use the assembly containing the **proxy**, not the contract. `AddRestProxies` reads the assembly mappings and registers scoped implementations.

```csharp
services.AddRestClient()
    .WithBaseUrl("https://api.example.com/")
    .AddRestProxies(typeof(SampleServiceClient).Assembly);
```

Use the application's configuration for real URLs. Keep a trailing slash on a base URL that includes a path so relative request URLs retain that path.

## Route a group to a different host

Set the second argument of `RestRoute` on the contracts that share a host, for example `[RestRoute("api/sample", "reporting")]`. Use the same group ID in the client configuration. The group ID is not part of the HTTP route.

```csharp
services.AddRestClient()
    .WithBaseUrl("https://api.example.com/")
    .Group("reporting", group => group.WithBaseUrl("https://reports.example.com/"))
    .AddRestProxies(typeof(SampleServiceClient).Assembly);
```

Use this registration **instead of** the ungrouped example. Contracts without a matching group use the default base URL. For dynamic settings, use `group.WithHttpClient((provider, client) => ...)`. Verify both grouped and ungrouped requests reach the intended hosts.
