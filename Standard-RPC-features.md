These sections outline the standard RPC features asynchronicity, exception support, and cancellation support - as opposed to [https://github.com/c80k/capnproto-dotnetcore/wiki/Promise-Pipelining](promise pipelining) and [tail calls](https://github.com/c80k/capnproto-dotnetcore/wiki/Tail-Calls), which are considered "advanced" features and therefore deserve their on pages.

# Asynchronicity

All RPC APIs are asynchronous by nature (and not "by default", which would suggest the availability of synchronous variants). This is simply because Cap'n Proto is a fundamentally asynchronous protocol, and condemning synchronous RPC "harmful" made its transition to everyday knowledge.


# Exception support

# Cancellation support