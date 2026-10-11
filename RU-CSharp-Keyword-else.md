[Українська](CSharp-Keyword-else) · [Русский](RU-CSharp-Keyword-else) · [English](EN-CSharp-Keyword-else) · [Deutsch](DE-CSharp-Keyword-else) · [Français](FR-CSharp-Keyword-else) · [Italiano](IT-CSharp-Keyword-else) · [Español](ES-CSharp-Keyword-else) · [繁體中文](ZH-TW-CSharp-Keyword-else) · [日本語](JA-CSharp-Keyword-else) · [한국어](KO-CSharp-Keyword-else)

# C#: `else`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Задает ветку для ложного результата предыдущего if; else if добавляет следующую проверку.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
if (condition) { ... } else { ... }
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
        int health = 80;
        if (health < 50) Console.WriteLine("Heal"); else Console.WriteLine("Ready");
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
        int level = 2;
        if (level == 0) Console.WriteLine("None");
        else if (level == 1) Console.WriteLine("Low");
        else Console.WriteLine("High");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
