[Українська](CSharp-Keyword-await) · [Русский](RU-CSharp-Keyword-await) · [English](EN-CSharp-Keyword-await) · [Deutsch](DE-CSharp-Keyword-await) · [Français](FR-CSharp-Keyword-await) · [Italiano](IT-CSharp-Keyword-await) · [Español](ES-CSharp-Keyword-await) · [繁體中文](ZH-TW-CSharp-Keyword-await) · [日本語](JA-CSharp-Keyword-await) · [한국어](KO-CSharp-Keyword-await)

# C#: `await`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Асинхронно ожидает awaitable-операцию и получает ее результат; ошибки операции появляются при await.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("Done");
```

Результат:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
var result = await operation;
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

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await).
