[Українська](CSharp-Keyword-if) · [Русский](RU-CSharp-Keyword-if) · [English](EN-CSharp-Keyword-if) · [Deutsch](DE-CSharp-Keyword-if) · [Français](FR-CSharp-Keyword-if) · [Italiano](IT-CSharp-Keyword-if) · [Español](ES-CSharp-Keyword-if) · [繁體中文](ZH-TW-CSharp-Keyword-if) · [日本語](JA-CSharp-Keyword-if) · [한국어](KO-CSharp-Keyword-if)

# C#: `if`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Выполняет блок, когда логическое выражение равно true.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
if (health < 50) System.Console.WriteLine("Low");
```

Результат:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
if (condition) { ... }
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
        int health = 35;
        if (health < 50) Console.WriteLine("Heal");
    }
}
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
        string? name = "Archer";
        if (name is { Length: > 0 }) Console.WriteLine(name.ToUpperInvariant());
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
