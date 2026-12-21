# Typed errors and response codes

With the default error dispatcher, declare the response on the interface, throw the corresponding payload from the implementation, and catch the typed exception in the consumer.

| Layer | Example for a missing result |
| --- | --- |
| Contract method | `[ResponseType(404, typeof(NotFoundError))]` |
| Service | `throw new ServiceException<NotFoundError>(new NotFoundError(id));` |
| HTTP response | Status `404` and the serialized `NotFoundError` |
| Generated client | `ServiceException<NotFoundError>` with `Payload.Id` |

The server's exception filter looks up the status by **payload type**. The client looks up the error type by **status code**. Keep both unique within an action. For example, use `NotFoundError` for 404 and `ConflictError` for 409 rather than using the same error DTO twice. Use one shared error envelope with a discriminator if multiple conditions share a status.

## Handle responses deliberately

- **Success:** `Task` has no result; `Task<T>` returns the deserialized payload. The client treats 2xx responses as successful and returns `default(T)` for a successful HEAD request or HTTP 204. `[ResponseType(201)]` alone does not make MVC return 201.
- **Declared failure:** Specify the payload type, not just the status. With the default dispatcher, catch `ServiceException<NotFoundError>` only where the caller can handle that condition. Check `error.Payload` rather than parsing an exception message.
- **Undeclared failure:** The server filter does not translate an unmatched exception into a declared error. Normal host error handling applies. The client throws `UnexpectedHttpStatusCodeException` for a non-success status absent from the contract.

Inspect the actual HTTP response when middleware, authorization, or validation can return the same status with a different body. A declared error type must match the serialized payload and the configured formatter. If the application replaces `IServiceErrorDispatcher`, follow its mapping on both sides.
