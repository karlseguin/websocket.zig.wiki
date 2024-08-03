# Overview
websocket.zig is being redesigned to use epoll (Linux) or kqueue (MacOS/BSD) where possible, and a naive thread-per-connection where not (windows). The API is changing to both accommodate this redesign and to hopefully improve usability.

# 1 - Server(H)
Instead of using `websocket.listen(H, allocator, &context, config)`, you must now create a `websocket.Server(H)` instance:

```zig
var server = websocket.Server(Handler).init(allocator, config);
defer server.deinit();
server.listen(&context); // blocking
```

## 1.1 server.stop()
A benefit of the above api is that `server.stop()` can now be called to stop the server. It is safe to call `server.stop()` from a separate thread.

# 2 - Handler Introspection
Previously, your `Handler` had to expose an `init` function and `handle` and `close` methods. The type of messages passed to `handle` depended on the `handle_ping`, `handle_pong` and `handle_close` configuration values.

Now websocket.zig will infer the behavior from your `Handler`. 

## 2.1 - init
`init` is unchanged and still required.

## 2.2 - close
Behaves like the previous version, but is now optional. If it _is_ defined, as before, it is guaranteed to be called exactly once.

## 2.3 - clientMessage
`handle` is renamed to `clientMessage`. This will only be called for text and binary messages. Four overloads are supported:

```zig
pub fn clientMessage(h: *H, data: []const u8) !void

pub fn clientMessage(h: *H, data: []const u8, tpe: ws.Message.TextType) !void

pub fn clientMessage(h: *H, allocator: Allocator, data: []const u8) !void

pub fn clientMessage(h: *H, allocator: Allocator, data: []const u8, tpe: ws.Message.TextType) !void
```

The `tpe` parameter is only useful if you care whether or a `text` or `binary` message was sent. Websocket.zig does not enforce the RFC's requirement that text messages be valid UTF8 (it's expensive to do, and if a client cares, it can do it itself).

The `allocator` acts like an arena allocator for the specific function call. It is actually a thread-local buffer with a fallback to an arena allocator, so it is particularly efficient. It is also particuarly useful for the changes to `conn.writeBuffer`.


## 2.4 - clientPing
If the a public method named `clientPing` is defined, it will be called for any ping messages received by the client. If not specified, websocket.zig will automatically respond with an appropriate `pong`.

```zig
pub fn clientPing(h: *Handler, data: []const u8) !void
```

## 2.5 - clientPong
If the a public method named `clientPong` is defined, it will be called for any pong messages received by the client. If not specified, the message is ignored.

```zig
pub fn clientPong(h: *Handler) !void
```

## 2.6 - clientClose
If the a public method named `clientClose` is defined, it will be called for any clsoe messages received by the client. If not specified, websocket.zig will echo the close message back to the serer.

*Y*ou almost certainly don't want to define this method. You almost certainly want the `close` method.**


```zig
pub fn clientClose(h: *Handler, data: []const u8) !void
```

# 3 - Thread Safety
For a given handler, there will only be 1 call to `clientMessage`, `clientPing`, `clientPong` `clientClose` or `close` at a time. As before, methods on the `conn` interface, including `close()` are thread-safe. 


