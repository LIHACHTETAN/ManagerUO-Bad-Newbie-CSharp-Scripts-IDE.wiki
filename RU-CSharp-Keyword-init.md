[Українська](CSharp-Keyword-init) · [Русский](RU-CSharp-Keyword-init) · [English](EN-CSharp-Keyword-init) · [Deutsch](DE-CSharp-Keyword-init) · [Français](FR-CSharp-Keyword-init) · [Italiano](IT-CSharp-Keyword-init) · [Español](ES-CSharp-Keyword-init) · [繁體中文](ZH-TW-CSharp-Keyword-init) · [日本語](JA-CSharp-Keyword-init) · [한국어](KO-CSharp-Keyword-init)

# C#: `init`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Позволяет присвоение свойства при инициализации объекта, а не произвольное изменение впоследствии.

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

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init).
