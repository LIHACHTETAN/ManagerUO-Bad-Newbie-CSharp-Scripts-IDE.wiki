[Українська](CSharp-Operators-Partial) · [Русский](RU-CSharp-Operators-Partial) · [English](EN-CSharp-Operators-Partial) · [Deutsch](DE-CSharp-Operators-Partial) · [Français](FR-CSharp-Operators-Partial) · [Italiano](IT-CSharp-Operators-Partial) · [Español](ES-CSharp-Operators-Partial) · [繁體中文](ZH-TW-CSharp-Operators-Partial) · [日本語](JA-CSharp-Operators-Partial) · [한국어](KO-CSharp-Operators-Partial)

# Sobrecarga de operadores y tipos parciales.

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

Un tipo nativo puede sobrecargar operadores permitidos, declarar conversiones y especificar comparaciones. Una operación de este tipo debe tener un significado claro. `partial` combina declaraciones de tipo en una compilación; una parte no se ejecuta automáticamente como un proyecto independiente.

```csharp
readonly record struct Amount(int Value)
{
    public static Amount operator +(Amount left, Amount right) => new(left.Value + right.Value);
}
Amount total = new Amount(2) + new Amount(3);
UO.Print(total.Value.ToString());
```

```csharp
partial class Counter
{
    public int Value { get; private set; }
}
partial class Counter
{
    public void Increment() => Value++;
}
var counter = new Counter();
counter.Increment();
UO.Print(counter.Value.ToString());
```

Documentación oficial: [Sobrecarga de operador y tipos parciales - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading).
