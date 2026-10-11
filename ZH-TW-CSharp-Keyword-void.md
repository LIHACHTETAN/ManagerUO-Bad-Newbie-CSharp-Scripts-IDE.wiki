[Українська](CSharp-Keyword-void) · [Русский](RU-CSharp-Keyword-void) · [English](EN-CSharp-Keyword-void) · [Deutsch](DE-CSharp-Keyword-void) · [Français](FR-CSharp-Keyword-void) · [Italiano](IT-CSharp-Keyword-void) · [Español](ES-CSharp-Keyword-void) · [繁體中文](ZH-TW-CSharp-Keyword-void) · [日本語](JA-CSharp-Keyword-void) · [한국어](KO-CSharp-Keyword-void)

# C#: `void`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

該方法不傳回值。呼叫作為語句使用； return 終止方法且沒有結果。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Report() { System.Console.WriteLine("Ready"); }
Report();
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
static void Report(string text) { ... }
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
        Reports.Show("Ready");
    }
}
public static class Reports { public static void Show(string text) { Console.WriteLine(text); } }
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
        Action<string> writer = Reports.Show;
        writer("Finished");
    }
}
public static class Reports { public static void Show(string text) { if (text.Length == 0) return; Console.WriteLine(text); } }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/void)。
