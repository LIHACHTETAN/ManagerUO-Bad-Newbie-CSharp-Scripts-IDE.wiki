[Українська](CSharp-Keyword-volatile) · [Русский](RU-CSharp-Keyword-volatile) · [English](EN-CSharp-Keyword-volatile) · [Deutsch](DE-CSharp-Keyword-volatile) · [Français](FR-CSharp-Keyword-volatile) · [Italiano](IT-CSharp-Keyword-volatile) · [Español](ES-CSharp-Keyword-volatile) · [繁體中文](ZH-TW-CSharp-Keyword-volatile) · [日本語](JA-CSharp-Keyword-volatile) · [한국어](KO-CSharp-Keyword-volatile)

# C#: `volatile`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Визначає правила видимості читання та запису поля між потоками. Не робить складену операцію на кшталт counter++ атомарною.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new State().Stopped);
class State { public volatile bool Stopped = false; }
```

Результат:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
private volatile bool stopping;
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
        Worker worker = new();
        await Task.Run(() => worker.Stopping = true);
        Console.WriteLine(worker.Stopping);
    }
}
public sealed class Worker { public volatile bool Stopping; }
```

## Приклад 2: інша практична форма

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
        State state = new();
        state.Publish();
        Console.WriteLine(state.IsReady);
    }
}
public sealed class State { private volatile bool ready; public bool IsReady => ready; public void Publish() { ready = true; } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/volatile).
