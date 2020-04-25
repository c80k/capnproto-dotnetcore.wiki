# Enums

Schema enums are mapped to C# enums.

Example schema:
```capnp
enum TestEnum {
  foo @0;
  bar @1;
  baz @2;
  qux @3;
  quux @4;
  corge @5;
  grault @6;
  garply @7;
}
```

Example output:
```csharp
public enum TestEnum : ushort
{
    foo,
    bar,
    baz,
    qux,
    quux,
    corge,
    grault,
    garply
}
```

Every generated C# enum defines `ushort` as its base type because Cap'n Proto enums are always encoded with 16 bits.

# Structs

For a struct definition like this:

```capnp
struct SomeStruct {
    ...
}
```

the generated code looks like this:

```csharp
public class SomeStruct : ICapnpSerializable
{
    public const UInt64 typeId = 0xa0a8f314b80b63fdUL;
    void ICapnpSerializable.Deserialize(DeserializerState arg_)
    {
        ...
    }

    public void serialize(WRITER writer)
    {
        ...
    }

    public void applyDefaults()
    {
        ...
    }

    void ICapnpSerializable.Serialize(SerializerState arg_)
    {
        serialize(arg_.Rewrap<WRITER>());
    }

    public struct READER
    {
        readonly DeserializerState ctx;
        public READER(DeserializerState ctx)
        {
            this.ctx = ctx;
        }

        public static READER create(DeserializerState ctx) => new READER(ctx);
        public static implicit operator DeserializerState(READER reader) => reader.ctx;
        public static implicit operator READER(DeserializerState ctx) => new READER(ctx);
        ...
    }

    public class WRITER : SerializerState
    {
        ...
    }

}
```

## Domain class

`SomeStruct` is the _domain class_. It is independent of any serialization/deserialization context and provides somewhat better usability compared to the reader/writer classes. It is especially used for capability interfaces. However, using it costs some serialization/deserialization overhead compared to using the reader/writer classes directly. The `ICapnpSerializable` implementation does exactly that. You may also have noticed the `applyDefaults` method. 
