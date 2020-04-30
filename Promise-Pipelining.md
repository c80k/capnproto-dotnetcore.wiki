Promise pipelining is one of Cap'n Proto's unique selling points. Let's say we have a method which eventually returns another capability:

```capnp
interface SomeService
{
  doSomething @0 (arg: Int32);
}

interface SomeServiceFactory
{
  createSomeService @0 () -> (cap: SomeService);
}
```

We'll get this method:

```csharp
public Task<ISomeService> CreateSomeService(CancellationToken cancellationToken_);
```

Application code might look like this:

```csharp
async Task DoIt(ISomeServiceFactory factory)
{
    var task = factory.CreateSomeService();
    var service = await task;
    await service.DoSomething(123);
}
```

Obviously, the snippet has two `await` expressions. From a protocol point of view, we get two sequential network roundtrips: one for `CreateSomeService`, the other one for `DoSomething`. Can we do better than that? The answer is: Yes. On the protocol level, we formulate the call to `DoSomething` in a way that does not depend on the reply from `CreateSomeService`. In natural language, we'd request something like "_Call DoSomething on the capability which will be returned by CreateSomeService_". We can send this request _immediately_, without having to wait for `CreateSomeService` to return. Cap'n Proto supports exactly that, and it's called promise pipelining. From a syntactical point of view, it is about immediately transforming `Task<ISomeService>` in `ISomeService`. This is what the extension method `Impatient.Eager()` does:

```csharp
async Task DoIt(ISomeServiceFactory factory)
{
    var service = factory.CreateSomeService().Eager();
    await service.DoSomething(123);
}
```


