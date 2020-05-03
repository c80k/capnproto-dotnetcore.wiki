TCP is currently the only transport layer which `Capnp.Net.Runtime` supports out of the box. If you ever need it, you should be easy to add more transport layers by yourself. It is unlikely that you need to modify `Capnp.Net.Runtime` code itself for doing that, since the basic building blocks are public. E.g. the test assembly `Capnp.Net.Runtime.Tests` implements an `EnginePair`, which establishes a more or less direct bridge between two `RpcEngine` instances. The rest of this page focuses on the two main TCP actors: `TcpRpcClient` and `TcpRpcServer`.

Both classes do exactly what you expect them to do: While `TcpRpcServer` listens on a TCP port, accepts incoming connections and provides them with a RPC protocol engine, `TcpRpcClient` establishes a connection to a Cap'n Proto server. Both classes act by default on an unsecured, uncompressed TCP connection, like their C++ counterparts `capnp::EzRpcClient` and `capnp::EzRpcServer` do. This means that they are out-of-the-box interoperable with other Cap'n Proto implementations. If you need special features, like compression or TLS, you may do so by injecting an appropriate midlayer (will be described later on).

# TcpRpcServer

It is highly recommended to construct a `TcpRpcServer` instance with the parameterless constructor. This way, you may apply configuration options before starting client acceptance:

```csharp
using var server = new TcpRpcServer();
... // configure
server.StartAccepting(...);
```
