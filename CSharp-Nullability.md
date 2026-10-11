[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, nullable-типи та перевірки

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`T?` для типу значення допускає відсутність значення, наприклад `int?`. Nullable-анотації типів посилань допомагають компілятору знаходити потенційне звернення до `null`; вони не додають автоматичну runtime-перевірку. `?.` виконує умовний доступ, `??` задає заміну, `??=` присвоює при `null`.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Результат:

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

Оператор `!` пригнічує попередження аналізу null, але не запобігає виключенню. Для nullable-типу значення перевіряйте `HasValue`, використовуйте шаблон або `GetValueOrDefault`. Відсутній об'єкт та числовий нуль – різні стани.

Офіційна документація: [null, nullable-типи та перевірки – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

