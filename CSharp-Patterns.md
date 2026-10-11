[Українська](CSharp-Patterns) · [Русский](RU-CSharp-Patterns) · [English](EN-CSharp-Patterns) · [Deutsch](DE-CSharp-Patterns) · [Français](FR-CSharp-Patterns) · [Italiano](IT-CSharp-Patterns) · [Español](ES-CSharp-Patterns) · [繁體中文](ZH-TW-CSharp-Patterns) · [日本語](JA-CSharp-Patterns) · [한국어](KO-CSharp-Patterns)

# Зіставлення зі зразком

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Шаблон одночасно перевіряє значення та може витягувати дані. Доступні шаблони констант, типів, властивостей, позицій, відносин, списків та логічні комбінації `and`, `or`, `not`. `_` позначає відкинуте значення.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

Офіційна документація: [Зіставлення зі зразком — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns).

