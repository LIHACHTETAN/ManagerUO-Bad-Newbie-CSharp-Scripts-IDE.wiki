[Українська](CSharp-Patterns) · [Русский](RU-CSharp-Patterns) · [English](EN-CSharp-Patterns) · [Deutsch](DE-CSharp-Patterns) · [Français](FR-CSharp-Patterns) · [Italiano](IT-CSharp-Patterns) · [Español](ES-CSharp-Patterns) · [繁體中文](ZH-TW-CSharp-Patterns) · [日本語](JA-CSharp-Patterns) · [한국어](KO-CSharp-Patterns)

# Сопоставление с образцом

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Шаблон одновременно проверяет значение и может извлекать данные. Доступны шаблоны констант, типов, свойств, позиций, отношений, списков и логические комбинации `and`, `or`, `not`. `_` обозначает отброшенное значение.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

Результат:

```text
True
```

<!-- SIMPLE-CSharp-END -->

```csharp
object value = "backpack";
if (value is string { Length: > 0 } name)
{
    UO.Print(name);
}
```

```csharp
int[] numbers = [1, 2, 3];
string shape = numbers switch
{
    [1, .., 3] => "starts with 1 and ends with 3",
    [] => "empty",
    _ => "other"
};
UO.Print(shape);
```

Официальная документация: [Сопоставление с образцом — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns).

