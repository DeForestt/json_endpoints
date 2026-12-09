# json-endpoints

JSON request-body decorators for AFlat HTTP servers. Import `Get`, `Post`,
`Put`, `Delete`, `Patch`, `Options`, or `Head` from `Async` for
`listenAsync()` servers, or from `Sync` for `listen()` servers.

The entity type must sign `JsonSerializable` and provide an `init(JSON) ->
Self!` constructor that loads its fields with `loadFromJSON`. The decorated
handler receives the constructed entity after the request and route path.
Parsing and construction errors are returned as HTTP 400 Bad Request responses.
Construction errors include the prefix `Could not construct entity:`.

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

Class-level `when (T signs JsonSerializable)` causes the
current compiler to omit these generic decorator types, so this requirement
is currently documented rather than enforced by a guard.
