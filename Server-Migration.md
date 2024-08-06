# Overview
websocket.zig is being redesigned to use epoll (Linux) or kqueue (MacOS/BSD) where possible, and a naive thread-per-connection where not (windows). The API is changing to both accommodate this redesign and to hopefully improve usability.

# websocket.blockingMode() bool
This can be used to determine if websocket.zig is running in Blocking or NonBlocking mode. Comptime safe.

# Server(H)
Instead of using `websocket.listen(H, allocator, &context, config)`, you must now create a `websocket.Server(H)` instance:

```zig
var server = websocket.Server(Handler).init(allocator, config);
defer server.deinit();
server.listen(&context); // blocking
```

## server.stop()
A benefit of the above api is that `server.stop()` can now be called to stop the server. It is safe to call `server.stop()` from a separate thread.

# Handler Capabilities
Previously, your `Handler` had to expose an `init` function and `handle` and `close` methods. The type of messages passed to `handle` depended on the `handle_ping`, `handle_pong` and `handle_close` configuration values.

Now websocket.zig will infer the behavior from your `Handler`. 

## init
`init` is unchanged and still required.

## close
Behaves like the previous version, but is now optional. If it _is_ defined, as before, it is guaranteed to be called exactly once.

## clientMessage
`handle` is renamed to `clientMessage`. This will only be called for text and binary messages. Four overloads are supported:

```zig
pub fn clientMessage(h: *H, data: []const u8) !void

pub fn clientMessage(h: *H, data: []const u8, tpe: ws.Message.TextType) !void

pub fn clientMessage(h: *H, allocator: Allocator, data: []const u8) !void

pub fn clientMessage(h: *H, allocator: Allocator, data: []const u8, tpe: ws.Message.TextType) !void
```

The `tpe` parameter is only useful if you care whether or a `text` or `binary` message was sent. Websocket.zig does not enforce the RFC's requirement that text messages be valid UTF8 (it's expensive to do, and if a client cares, it can do it itself).

The `allocator` acts like an arena allocator for the specific function call. It is actually a thread-local buffer with a fallback to an arena allocator, so it is particularly efficient. It is also particularly useful for the changes to `conn.writeBuffer`.

## clientPing
If the a public method named `clientPing` is defined, it will be called for any ping messages received by the client. If not specified, websocket.zig will automatically respond with an appropriate `pong`.

```zig
pub fn clientPing(h: *Handler, data: []const u8) !void
```

## clientPong
If the a public method named `clientPong` is defined, it will be called for any pong messages received by the client. If not specified, the message is ignored.

```zig
pub fn clientPong(h: *Handler) !void
```

## clientClose
If the a public method named `clientClose` is defined, it will be called for any close messages received by the client. If not specified, websocket.zig will echo the close message back to the serer.

**You almost certainly don't want to define this method. You almost certainly want the `close` method.**


```zig
pub fn clientClose(h: *Handler, data: []const u8) !void
```

## afterInit
The `afterInit` method remains optional. As a reminder, `afterInit` is called after the handshake response has been sent and is the first time it is safe to use `conn.write()`.

It now supports two overloads:

```zig
pub fn afterInit(h: *Handler) !void

pub fn afterInit(h: *Handler, ctx: anytype) !void
```

This is the same ctx passed to `init` and is meant for cases where the `ctx` is only needed when the initial connection is established.

# conn.writeBuffer
`conn.writeBuffer` now takes an allocator. When used with the optional allocator available to `clientMessage`, `deinit` does not need to be called:

```zig
pub fn clientMessage(h: *Handler, allocator: Allocator, data: []const u8) !void {
    var wb = conn.writeBuffer(.text, allocator);
    try std.fmt.format(wb.writer(), "it's over {d}!!!", .{9000});
    try wb.flush();
}
```

# Config
The configuration structure has changed significantly. Refer for the [readme](https://github.com/karlseguin/websocket.zig/tree/nonblocking?tab=readme-ov-file#config) for a list of configuration options.

Of particular interest:

* `thread_pool.count` - the number of threads used to process messages, these are the threads which parses the client messages and invoke your handler's methods.
* `thread_pool.buffer_size` - if you are using the optional allocator passed to the `clientMessage` overload, consider setting this to a value appropriate for your allocations. The allocator is a special fallback allocator which uses a thread-local buffer (of `buffer_size` size) and an arena allocator. This will require `thread_pool.count * thread_pool.buffer_size` which is relatively small given how efficient it is for any dynamic allocations
* `buffers.pool` - By default, each connection gets its own buffer to parse messages. Larger messages uses the larger buffer pool (`buffers.large_count` and `buffers.large_size`). The size of this default buffer is `buffers.size`. Per-connection buffer is particularly well suited when you expect clients to send a constant stream of messages. Obviously, this will take `# of connections * buffers.size` memory. If you're expecting clients to send infrequent messages, you can use a small buffer pool by settings `buffers.pool` which can result in lower memory usage, at the cost of a bit of overhead.

# Thread Safety
For a given handler, there will only be 1 call to `clientMessage`, `clientPing`, `clientPong` `clientClose` or `close` at a time. As before, methods on the `conn` interface, including `close()` are thread-safe. 

# conn.writeClose / conn.close
Closing used to involve using `conn.writeClose()` (or a variant) and then calling `conn.close()`. And even then, the connection would only be closed at some point after the call was made.

Now `conn.close(opts)` combines everything and will close the connection immediately. Default `opts` are: .`{.code = 1000, .reason = ""}`.

# websocket.testing

`expectText()` was changed to `expectMessage(type, data)` which is more generic for asserting any type of message

`expectClose()` was added
