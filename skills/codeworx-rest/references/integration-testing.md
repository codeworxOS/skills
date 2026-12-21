# Test the HTTP endpoint and generated proxy

Use the application's existing test host when available. A direct service call cannot verify route discovery, model binding, HTTP status codes, or client deserialization.

The following xUnit example uses `Microsoft.AspNetCore.TestHost`, the sample contract and implementation from [SKILL.md](../SKILL.md), and `SampleServiceClient` from the [client generation guide](client-generation.md). Adjust the generated namespace to the target project's root namespace and output directory.

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Threading.Tasks;
using Codeworx.Rest;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Sample.Client.Generated;
using Sample.Contract;
using Sample.Service;
using Xunit;

public class SampleServiceTests
{
    [Fact]
    public async Task GetResultReturnsDetailsAndMapsMissingResults()
    {
        using var server = new TestServer(new WebHostBuilder()
            .ConfigureServices(services => services.AddControllers()
                .AddApplicationPart(typeof(SampleService).Assembly)
                .AddRestContract())
            .Configure(app =>
            {
                app.UseRouting();
                app.UseEndpoints(endpoints => endpoints.MapControllers());
            }));
        using var http = server.CreateClient();

        using var missing = await http.GetAsync("api/sample/2?includeDetails=true");
        Assert.Equal(HttpStatusCode.NotFound, missing.StatusCode);
        Assert.Equal(new NotFoundError(2), await missing.Content.ReadFromJsonAsync<NotFoundError>());

        var services = new ServiceCollection();
        services.AddRestClient()
            .WithTestingHttpClient(_ => http)
            .AddRestProxies(typeof(SampleServiceClient).Assembly);

        using var provider = services.BuildServiceProvider();
        using var scope = provider.CreateScope();
        var client = scope.ServiceProvider.GetRequiredService<ISampleService>();
        var result = await client.GetResultAsync(1, true);
        Assert.Equal(new ResultDto(1, "Sample details"), result);

        var error = await Assert.ThrowsAsync<ServiceException<NotFoundError>>(
            () => client.GetResultAsync(2, true));
        Assert.Equal(2, error.Payload.Id);
    }
}
```

## Choose additional cases based on the change

- **Binding:** Send conflicting query and form values to a POST action with `[QueryMember]`. Only the query value should count. Test a missing or invalid value with the host's validation settings.
- **Bodies and formats:** Check required and empty bodies, content types, stream bytes, and the configured serializers. Verify the success status explicitly when it is part of the contract.
- **Cancellation:** Cancel a pending request and assert `OperationCanceledException` or a derived exception. Verify the token is not serialized into the URL or body.
- **Discovery and access:** Check `[IgnoreApi]` against the OpenAPI document and test authorization separately. Check grouped clients against their intended base URLs.
- **Compatibility:** Run existing client tests and, when possible, call the changed server with the previous client. Regenerating the client alone can hide a breaking change.

Run `dotnet test` for the affected test project. If working in Codeworx.Rest itself, reuse `TestServerTestsBase` and its `Client<TContract>(FormatterSelection.Json)` helper in `test/Codeworx.Rest.IntegrationTests`; see `StatusCodeTests` and `ModelStateValidationControllerTests`.
