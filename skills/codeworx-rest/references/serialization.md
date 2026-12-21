# Request bodies and serialization

## POST, PUT, and cancellation

Keep request DTOs in the contract project. Prefer one `[BodyMember]` DTO per action so MVC reads the request body once. Keep identifiers in the route, options in the query string, and cancellation separate.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Codeworx.Rest;

namespace Sample.Contract;

public record SaveResultRequest(string Details);

[RestRoute("api/results")]
public interface IResultsService
{
    [RestPost]
    Task<ResultDto> CreateAsync(
        [BodyMember] SaveResultRequest request,
        CancellationToken cancellationToken);

    [RestPut("{id}")]
    Task<ResultDto> ReplaceAsync(
        int id,
        [BodyMember] SaveResultRequest request,
        [QueryMember] bool notify,
        CancellationToken cancellationToken);

    [RestPut("{id}/draft")]
    Task SaveDraftAsync(
        int id,
        [BodyMember(AllowNull = true)] SaveResultRequest? request,
        CancellationToken cancellationToken);
}
```

`ReplaceAsync` sends `PUT /api/results/1?notify=true` with a body such as `{"details":"Updated"}`. Pass the token through to database and HTTP calls. The client accepts at most one token. MVC supplies the server-side request cancellation token; the token itself does not travel over HTTP.

For an optional body, enable nullable annotations and define what an absent body means. `AllowNull = true` allows an empty body in MVC. An empty request, JSON `null`, and `{}` are distinct inputs; test the supported cases. Do not use `AllowNull` to bypass required field validation.

## Choose a media type

`AddRestClient()` registers System.Text.Json (`application/json`, the default) and plain text (`text/plain`). The default formatter supplies the request's `Accept` header. `[BodyMember]` can restrict request content types; `[ResponseType]` describes response content types. Neither attribute installs a formatter.

| Format | Client | Host |
| --- | --- | --- |
| JSON | Use the default or configure `.AddJsonFormatter(options => ...)`. For Newtonsoft.Json, reference `Codeworx.Rest.Formatters.Newtonsoft` and use `.AddNewtonsoftJsonFormatter()`. | Match property names, enum handling, and converters. Verify which formatter handles JSON if more than one is registered. |
| Protobuf | Reference `Codeworx.Rest.Formatters.Protobuf` and use `.AddProtobufFormatter(makeDefault: true)` for `application/x-protobuf`. | Configure compatible MVC input and output formatters and matching protobuf models. Preserve field numbers. |
| Plain text | Use `[BodyMember("text/plain")] string text` and `[ResponseType(200, typeof(string), "text/plain")]` for a text endpoint. | Ensure MVC can read `text/plain` requests and return unquoted text. A JSON formatter alone is insufficient. |
| Binary | Use `Stream` with an explicit media type, such as `[BodyMember("application/pdf")] Stream file` or `[ResponseType(200, typeof(Stream), "application/pdf")]` on a `Task<Stream>` action. | Configure stream input support for uploads and check the download's `Content-Type`. |

For multiple accepted request formats, use `[BodyMember("application/json", "text/plain")]` on a compatible type such as `string`. The client prefers the default formatter when allowed. For a stream upload it uses the first declared type or `application/octet-stream`. The consumer should dispose a returned stream after reading it.

For a custom format, implement `Codeworx.Rest.IContentFormatter` (`MimeType`, `SerializeAsync`, `DeserializeAsync`), register it in client DI, and provide matching MVC formatters. For a stateless, thread-safe formatter, use `services.AddSingleton<IContentFormatter, CustomFormatter>()`. Select its MIME type with `.DefaultFormatter(...)` if appropriate. Check request and response headers and round-trip both success and error bodies.
