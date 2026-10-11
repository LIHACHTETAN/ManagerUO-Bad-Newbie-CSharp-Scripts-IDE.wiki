[Українська](CSharp-Keyword-async) · [Русский](RU-CSharp-Keyword-async) · [English](EN-CSharp-Keyword-async) · [Deutsch](DE-CSharp-Keyword-async) · [Français](FR-CSharp-Keyword-async) · [Italiano](IT-CSharp-Keyword-async) · [Español](ES-CSharp-Keyword-async) · [繁體中文](ZH-TW-CSharp-Keyword-async) · [日本語](JA-CSharp-Keyword-async) · [한국어](KO-CSharp-Keyword-async)

# C#: `async`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Habilita la espera en el miembro invocable. El método puede devolver una Tarea, Tarea<T>, ValueTask o una secuencia asíncrona; async no inicia por sí solo un hilo separado.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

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

Resultado:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
async Task MethodAsync() { await ...; }
```

## Ejemplo 1: forma básica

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

## Ejemplo 2: otra forma práctica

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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async).
