[Українська](CSharp-Keyword-default) · [Русский](RU-CSharp-Keyword-default) · [English](EN-CSharp-Keyword-default) · [Deutsch](DE-CSharp-Keyword-default) · [Français](FR-CSharp-Keyword-default) · [Italiano](IT-CSharp-Keyword-default) · [Español](ES-CSharp-Keyword-default) · [繁體中文](ZH-TW-CSharp-Keyword-default) · [日本語](JA-CSharp-Keyword-default) · [한국어](KO-CSharp-Keyword-default)

# C#: `default`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

`default` даёт начальное значение типа или задаёт резервную ветку `switch`. Ограничение `where T : default` применяется к переопределению generic-метода или явной реализации интерфейса; оно не объявляет тело метода интерфейса.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = default;
string? name = default;
System.Console.WriteLine($"{count}:{name is null}");
```

Результат:

```text
0:True
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
default(T) / default / default:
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
        int count = default;
        string? name = default(string);
        Console.WriteLine($"{count}:{name is null}");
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
        int state = 9;
        switch (state) { case 1: Console.WriteLine("Known"); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

## Приклад 3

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
        IReport report = new Report();
        Console.WriteLine(report.Text());
    }
}
public interface IReport { string Text() => "default implementation"; }
public class Report : IReport { }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default).
