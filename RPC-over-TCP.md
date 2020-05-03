TCP is currently the only transport layer which `Capnp.Net.Runtime` supports out of the box. If you ever need it, you should be easy to add more transport layers by yourself. It is unlikely that you need to modify `Capnp.Net.Runtime` code itself for doing that, since the basic building blocks are public. E.g. the test assembly `Capnp.Net.Runtime.Tests` implements an `EnginePair`, which establishes a more or less direct bridge between two `RpcEngine` instances. The rest of this page focuses on the two main TCP actors: `TcpRpcClient` and `TcpRpcServer`.

Both classes do exactly what you expect them to do: While `TcpRpcServer` listens on a TCP port, accepts incoming connections and provides them with a RPC protocol engine, `TcpRpcClient` establishes a connection to a Cap'n Proto server. Both classes act by default on an unsecured, uncompressed TCP connection, like their C++ counterparts `capnp::EzRpcClient` and `capnp::EzRpcServer` do. This means that they are out-of-the-box interoperable with other Cap'n Proto implementations. If you need special features, like compression or TLS, you may do so by injecting an appropriate midlayer (will be described later on).

# TcpRpcServer

It is highly recommended to construct a `TcpRpcServer` instance with the parameterless constructor. This way, you may apply configuration options before starting client acceptance:

```csharp
using var server = new TcpRpcServer();
// configure
server.AddBuffering();
server.OnConnectionChanged += (s, c) => { ... };
server.Main = new MyInterface();
server.StartAccepting(...);
```

The snippet above shows `TcpRpcServer`'s extension points in action:
* Midlayers: `AddBuffering()` does indeed nothing but injecting a "buffering midlayer". Midlayers will be described later on. Buffering is recommended in almost every scenario (see also the [performance considerations](https://github.com/c80k/capnproto-dotnetcore/wiki/Performance-considerations)).
* The `OnConnectionChanged` event, which fires anytime a new connection is accepted or an existing connection is closed. The main purpose of that event is providing user feedback on connection state(s). But it might also be used to implement some basic access control: An event handle might decide to call `Close()` on a new connection, which will close it immediately, before _any_ RPC message being sent or received over it.

Most importantly, define the server's bootstrap capability by assigning `server.Main`. The most common pattern is that you derive a class from a generated capability interface and assign 'Main` to an instance of that class. The instance will be kept alive until `TcpRpcServer` gets `Dispose()`'d.

# TcpRpcClient

Again, it is highly recommended to construct a `TcpRpcClient` instance with the parameterless constructor, then configure, then start connecting:

```csharp
using var client = new TcpRpcClient();
// configure
client.AddBuffering();
client.Connect(...);
var main = client.GetMain<IMyInterface>();
```

Like with `TcpRpcServer`, the `TcpRpcClient` supports midlayers, and buffering is highly recommended. Note that the `Connect` method has asynchronous behavior (a better name would have been `BeginConnect`). The Task returned by `WhenConnected` returns when the connection was established or failed.

Calling `GetMain<T>()` queries the sever's bootstrap capability and returns a capability for it (whereby `T` is the bootstrap capability's interface type). Strictly speaking, it returns a _promise on the bootstrap capability_ (see [promise pipelining](https://github.com/c80k/capnproto-dotnetcore/wiki/Promise-Pipelining) for details). Therefore it is not required to wait for the connection to establish or the query to return. Just go ahead.

# Midlayers

