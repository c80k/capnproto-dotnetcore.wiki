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