[Українська](CSharp-Conversions) · [Русский](RU-CSharp-Conversions) · [English](EN-CSharp-Conversions) · [Deutsch](DE-CSharp-Conversions) · [Français](FR-CSharp-Conversions) · [Italiano](IT-CSharp-Conversions) · [Español](ES-CSharp-Conversions) · [繁體中文](ZH-TW-CSharp-Conversions) · [日本語](JA-CSharp-Conversions) · [한국어](KO-CSharp-Conversions)

# Transformations and parsing of values

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

Implicit conversion is performed without casting if the types allow it. The explicit is written `(Type)value`. Casting a number does not replace parsing a string. `TryParse` allows you to check the text without exception, and `checked` detects integer overflow.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count + 1);
```

Result:

```text
13
```

<!-- SIMPLE-CSharp-END -->

```csharp
int number = 42;
double wide = number;
int whole = (int)12.9;
if (int.TryParse("350", out int delay))
{
    await WaitAsync(delay);
}
UO.Print($"{wide}, {whole}");
```

Use `is` for type checking and `as` for reference type conversion, with the result being `null` if there is a mismatch. Boxing boxes the value type into `object`, unboxing requires a suitable source type.

```csharp
object value = "target";
if (value is string name)
{
    UO.Print(name.ToUpperInvariant());
}
long limit = checked((long)int.MaxValue + 1);
UO.Print(limit.ToString());
```

Official documentation: [Value Conversions and Parsing - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/casting-and-type-conversions).

