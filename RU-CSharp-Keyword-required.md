[Українська](CSharp-Keyword-required) · [Русский](RU-CSharp-Keyword-required) · [English](EN-CSharp-Keyword-required) · [Deutsch](DE-CSharp-Keyword-required) · [Français](FR-CSharp-Keyword-required) · [Italiano](IT-CSharp-Keyword-required) · [Español](ES-CSharp-Keyword-required) · [繁體中文](ZH-TW-CSharp-Keyword-required) · [日本語](JA-CSharp-Keyword-required) · [한국어](KO-CSharp-Keyword-required)

# C#: `required`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Требует, чтобы вызов задал член во время инициализации, если конструктор не обозначен SetsRequiredMembers.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item { Name = "Ore" };
System.Console.WriteLine(item.Name);
class Item { public required string Name { get; init; } }
```

Результат:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
public required string Name { get; init; }
```

## Приклад 1: базова форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
```

## Пример 2: другая практическая форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required).
