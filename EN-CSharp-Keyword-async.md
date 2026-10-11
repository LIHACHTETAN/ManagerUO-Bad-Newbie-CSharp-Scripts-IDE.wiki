[Українська](CSharp-Keyword-async) · [Русский](RU-CSharp-Keyword-async) · [English](EN-CSharp-Keyword-async) · [Deutsch](DE-CSharp-Keyword-async) · [Français](FR-CSharp-Keyword-async) · [Italiano](IT-CSharp-Keyword-async) · [Español](ES-CSharp-Keyword-async) · [繁體中文](ZH-TW-CSharp-Keyword-async) · [日本語](JA-CSharp-Keyword-async) · [한국어](KO-CSharp-Keyword-async)

# C#: `async`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Enables await in the callable member. The method can return a Task, Task<T>, ValueTask or an async sequence; async does not itself start a separate thread.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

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

Result:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
async Task MethodAsync() { await ...; }
```

## Example 1: simple form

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

## Example 2: another practical form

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

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async).
