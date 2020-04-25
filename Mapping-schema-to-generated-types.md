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

`SomeStruct` is the _domain class_. It is independent of any serialization/deserialization context and provides somewhat better usability compared to the reader/writer classes. It is especially used for capability interfaces. However, using it costs some serialization/deserialization overhead compared to using the reader/writer classes directly. The `ICapnpSerializable` implementation does exactly that: It is for deserializing from `DeserializerState` or serializing to `SerializerState`.

The `applyDefaults` method sets every members to its schema-defined default value (in case it is specified). This does **not** happen automatically inside the constructor for performance reasons: Let's say you actually want to initialize the instance from a `DeserializerState`. Then, first applying default values would be a waste of time.

## READER

The nested `READER` struct is for reading a Cap'n Proto message. As opposed to the domain class, it is just a view of raw message data. Hence, it is a very lightweight wrapper around its underlying `DeserializerState`. The implicit conversion operators make it even appear equivalent to the `DeserializerState`.

## WRITER

The nested `WRITER` class is for building a Cap'n Proto message. Again, it is just a view. The `WRITER` class inherits from `SerializerState`. You may convert any `SerializerState s` into any specialization `T` by calling `s.Rewrap<T>()` (but ensure that the intended conversion actually makes sense).

# Unions

Unions are generated pretty much like structs, but there are some particularities. Let's consider this example:

```capnp
struct TestUnion {
  union0 :union {
    ...
  }
```

The generated code looks like this:

```csharp
public class TestUnion
{
    ...
    public TestUnion.union0 Union0
    {
        get;
        set;
    }
    ...
    public class union0 : ICapnpSerializable
    {
        public const UInt64 typeId = 0xfc76a82eecb7a718UL;
        public enum WHICH : ushort
        {
            ....
            undefined = 65535
        }

        private WHICH _which = WHICH.undefined;
        private object _content;
        public WHICH which
        {
            get => _which;
            set
            {
                ...
            }
        }
        ...
        public struct READER...
        ...
        public class WRITER : SerializerState
        ...
    }
}
```

Like a struct, union code has a domain class, a reader, and a writer.