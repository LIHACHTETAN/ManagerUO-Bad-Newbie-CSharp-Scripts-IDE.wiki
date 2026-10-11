[Українська](CSharp-Keyword-void) · [Русский](RU-CSharp-Keyword-void) · [English](EN-CSharp-Keyword-void) · [Deutsch](DE-CSharp-Keyword-void) · [Français](FR-CSharp-Keyword-void) · [Italiano](IT-CSharp-Keyword-void) · [Español](ES-CSharp-Keyword-void) · [繁體中文](ZH-TW-CSharp-Keyword-void) · [日本語](JA-CSharp-Keyword-void) · [한국어](KO-CSharp-Keyword-void)

# C#: `void`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Метод не возвращает значение. Вызов используется как оператор; return завершает метод без результата.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Report() { System.Console.WriteLine("Ready"); }
Report();
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
static void Report(string text) { ... }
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
        Reports.Show("Ready");
    }
}
public static class Reports { public static void Show(string text) { Console.WriteLine(text); } }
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
        Action<string> writer = Reports.Show;
        writer("Finished");
    }
}
public static class Reports { public static void Show(string text) { if (text.Length == 0) return; Console.WriteLine(text); } }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/void).
