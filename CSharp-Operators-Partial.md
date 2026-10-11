[Українська](CSharp-Operators-Partial) · [Русский](RU-CSharp-Operators-Partial) · [English](EN-CSharp-Operators-Partial) · [Deutsch](DE-CSharp-Operators-Partial) · [Français](FR-CSharp-Operators-Partial) · [Italiano](IT-CSharp-Operators-Partial) · [Español](ES-CSharp-Operators-Partial) · [繁體中文](ZH-TW-CSharp-Operators-Partial) · [日本語](JA-CSharp-Operators-Partial) · [한국어](KO-CSharp-Operators-Partial)

# Перевантаження операторів та partial-типи

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Власний тип може перевантажувати дозволені оператори, оголошувати перетворення та задавати порівняння. Така операція повинна мати зрозуміле значення. `partial` поєднує оголошення типу при одній компіляції; одна частина не виконується як самостійний проект автоматично.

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

Офіційна документація: [Перевантаження операторів та partial-типи - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading).
