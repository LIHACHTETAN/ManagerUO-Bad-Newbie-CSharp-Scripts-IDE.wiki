[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, nullable types and checks

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

`T?` for a value type allows no value, for example `int?`. Nullable annotations on reference types help the compiler find potential references to `null`; they do not add automatic runtime checking. `?.` performs conditional access, `??` specifies replacement, `??=` assigns under `null`.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Result:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

The `!` operator suppresses the null parse warning, but does not prevent the exception. For a nullable value type, check `HasValue`, use a wildcard, or `GetValueOrDefault`. A missing object and a numeric zero are different states.

Official documentation: [null, nullable types and validations - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

