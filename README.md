# json-endpoints

JSON request-body decorators for AFlat HTTP servers. Import `Get`, `Post`,
`Put`, `Delete`, `Patch`, `Options`, or `Head` from `Async` for
`listenAsync()` servers, or from `Sync` for `listen()` servers.

The entity type must sign `JsonSerializable` and provide an `init(JSON) ->
Self!` constructor that loads its fields with `loadFromJSON`. The decorated
handler receives the constructed entity after the request and route path.
Parsing and construction errors are returned through the server's normal
error handling (currently an HTTP 500 response).

```aflat
import Post from "Async";

class MyServer signs Server {
    async fn create(HTTPMessage request, uni_string path, Message entity)
        -> HTTPResponse! : Post::<Message>("/messages") {
        return res.accept::<HTTPResponse>(new HTTPResponse(entity.text, "200", "OK"));
    };
    fn init() { return my; };
};
```

These decorators require an AFlat standard library whose `Endpoint` and
`AsyncEndpoint` expose the `dispatch` hook used by `HTTP/Server`.
Run `aflat test` to exercise the sync and async decorators.

With the current local AFlat toolchain, sync decorator instantiation fails
while resolving the standard-library `Endpoint._call` initializer, so the
full test suite does not yet compile. The async decorators can be tested
independently. Class-level `when (T signs JsonSerializable)` also causes the
current compiler to omit these generic decorator types, so this requirement
is currently documented rather than enforced by a guard.
