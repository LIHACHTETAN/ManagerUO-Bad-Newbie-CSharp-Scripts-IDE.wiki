[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# Рядки, форматування та регулярні вирази

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Рядки незмінні. Звичайний рядок використовує escape-послідовності, verbatim-рядок `@"..."` зберігає зворотні сліші, інтерполірований `$"..."` підставляє вирази, raw-рядок використовує кілька лапок для багаторядкового тексту. Форматування числа залежить від обраної культури.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

Для накопичення великого тексту використовуйте `StringBuilder`. Для порівнянь явно вибирайте `StringComparison` або `StringComparer`. `char` не завжди представляє цілий символ, видимий користувачеві; під час обробки Unicode враховуйте `Rune` та текстові елементи.

Офіційна документація: [Рядки, форматування та регулярні вирази – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/).

