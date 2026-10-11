[Українська](CSharp-Keyword-volatile) · [Русский](RU-CSharp-Keyword-volatile) · [English](EN-CSharp-Keyword-volatile) · [Deutsch](DE-CSharp-Keyword-volatile) · [Français](FR-CSharp-Keyword-volatile) · [Italiano](IT-CSharp-Keyword-volatile) · [Español](ES-CSharp-Keyword-volatile) · [繁體中文](ZH-TW-CSharp-Keyword-volatile) · [日本語](JA-CSharp-Keyword-volatile) · [한국어](KO-CSharp-Keyword-volatile)

# C#: `volatile`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

定義線程間字段的讀寫可見性規則。不會使像 counter++ 這樣的複合操作原子化。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new State().Stopped);
class State { public volatile bool Stopped = false; }
```

結果:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
private volatile bool stopping;
```

## 例1：基本形式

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

## 例2：另一種實用形式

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

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/volatile)。
