[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# Строки, форматирование и регулярные выражения

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Строки неизменяемы. Обычная строка использует escape-последовательности, verbatim-строка `@"..."` сохраняет обратные слеши, интерполированная `$"..."` подставляет выражения, raw-строка использует несколько кавычек для многострочного текста. Форматирование числа зависит от выбранной культуры.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "ore";
System.Console.WriteLine(name.ToUpperInvariant());
System.Console.WriteLine($"Length={name.Length}");
```

Результат:

```text
ORE
Length=3
```

<!-- SIMPLE-CSharp-END -->

```csharp
string path = @"C:\Games\UltimaOnline";
int amount = 12;
string message = $"Amount={amount:D3}";
UO.Print(message);
UO.Print(path);
```

```csharp
using System.Text.RegularExpressions;
string text = "HP: 42";
Match match = Regex.Match(text, @"\d+");
if (match.Success && int.TryParse(match.Value, out int hp))
{
    UO.Print(hp.ToString());
}
```

Для накопления большого текста используйте `StringBuilder`. Для сравнений явно выбирайте `StringComparison` или `StringComparer`. `char` не всегда представляет целый символ, видимый пользователю; при обработке Unicode учитывайте `Rune` и текстовые элементы.

Официальная документация: [Строки, форматирование и регулярные выражения — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/).

