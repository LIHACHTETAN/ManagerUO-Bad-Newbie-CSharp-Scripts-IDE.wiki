[Українська](CSharp-Keyword-async) · [Русский](RU-CSharp-Keyword-async) · [English](EN-CSharp-Keyword-async) · [Deutsch](DE-CSharp-Keyword-async) · [Français](FR-CSharp-Keyword-async) · [Italiano](IT-CSharp-Keyword-async) · [Español](ES-CSharp-Keyword-async) · [繁體中文](ZH-TW-CSharp-Keyword-async) · [日本語](JA-CSharp-Keyword-async) · [한국어](KO-CSharp-Keyword-async)

# C#: `async`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Позволяет await в callable-члене. Метод может возвращать Task, Task<T>, ValueTask или async-последовательность; Async сам не запускает отдельный поток.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
async System.Threading.Tasks.Task<int> ReadAsync()
{
    await System.Threading.Tasks.Task.Delay(1);
    return 7;
}
System.Console.WriteLine(await ReadAsync());
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
async Task MethodAsync() { await ...; }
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
        int result = await Jobs.DoubleAsync(4);
        Console.WriteLine(result);
    }
}
public static class Jobs { public static async Task<int> DoubleAsync(int value) { await Task.Delay(1); return value * 2; } }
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
        Task<int>[] jobs = [Jobs.CountAsync(2), Jobs.CountAsync(3)];
        int[] results = await Task.WhenAll(jobs);
        Console.WriteLine(results.Sum());
    }
}
public static class Jobs { public static async Task<int> CountAsync(int value) { await Task.Yield(); return value; } }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async).
